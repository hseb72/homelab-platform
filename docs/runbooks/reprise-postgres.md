# Reprise du PostgreSQL mutualisé (CloudNativePG)

Runbook de reprise après sinistre du cluster CNPG `postgres` (ns `postgres`),
qui porte les bases de toutes les applications consommatrices du socle.
Objectifs fixés dans l'issue #48 : **RPO quasi nul** et **RTO inférieur à 4 h**.

> **Limite actuelle, à lire avant tout.** Les sauvegardes (base backups et WAL)
> vont dans le seau `postgres-backups` du **MinIO mutualisé, sur le même nœud**.
> Ce runbook couvre la perte de la base (corruption, suppression, erreur
> humaine, PVC perdu) ; il ne couvre **pas** la perte du nœud ou de son disque,
> qui emporte aussi les sauvegardes. Il faudra une copie hors du cluster
> (suite de l'issue #48) pour que ce cas soit couvert : la procédure sera la
> même, avec `endpointURL` pointé vers la copie externe.

## 1. Ce qui est en place

| Élément | Réglage | Source |
|---|---|---|
| Base backup | quotidienne, 3 h 05 (`ScheduledBackup`) | `platform/instance.yaml`, `postgres.backup.schedule` |
| Archivage WAL | continu, `archive_timeout: 60s` | `postgres.parameters.archive_timeout` |
| Rétention | 30 jours de PITR | `postgres.backup.retentionPolicy` |
| Cible | `s3://postgres-backups/` sur `minio.minio:9000` | `postgres.backup.destinationPath` |
| Alertes | archivage en échec ou en retard, base backup > 26 h ou en échec, métriques absentes | `system/monitoring/values.yaml` (`postgres-continuite`) |

RPO attendu : environ 1 minute (le dernier segment WAL non archivé est perdu).
RTO attendu : restauration de la base backup (taille de la base) + rejeu d'au
plus 24 h de WAL, à chronométrer (§ 5).

## 2. Vérifications courantes (lecture seule)

```bash
# État du cluster, dernière sauvegarde, point de restauration le plus ancien
kubectl -n postgres get cluster postgres -o jsonpath='{.status.lastSuccessfulBackup}{"\n"}{.status.firstRecoverabilityPoint}{"\n"}'
kubectl -n postgres get backups --sort-by=.metadata.creationTimestamp | tail -5
kubectl -n postgres get scheduledbackups

# Réglage effectif de l'archivage
kubectl -n postgres exec postgres-1 -c postgres -- psql -U postgres -Atc "SHOW archive_timeout"
kubectl -n postgres exec postgres-1 -c postgres -- psql -U postgres -Atc \
  "SELECT archived_count, failed_count, last_archived_time, now() - last_archived_time FROM pg_stat_archiver"

# Plugin kubectl cnpg, s'il est installé : synthèse complète
kubectl cnpg status postgres -n postgres
```

### Supervision

Les alertes reposent sur les métriques de l'exportateur CNPG (port 9187 des
pods, PodMonitor créé par `postgres.monitoring: true`). Vérifier dans Grafana
(Explore) que `cnpg_collector_up{namespace="postgres"}` existe. S'il manque
(alerte `PostgresMetriquesAbsentes`), la cause la plus probable est la
NetworkPolicy `postgres-clients-only`, qui n'admet que les namespaces étiquetés
`platform-patterns.io/postgres-client`. Deux issues :

- étiqueter le ns `monitoring` (`kubectl label ns monitoring
  platform-patterns.io/postgres-client=true`) : simple, mais ouvre aussi le port
  5432 à vmagent ;
- mieux : une règle de NetworkPolicy dédiée au port 9187 depuis `monitoring`,
  à ajouter au chart `platform` de platform-patterns.

Les règles d'alerte sont posées par la release Helm `monitoring` : après
modification de `system/monitoring/values.yaml`, rejouer le `helm upgrade`
de `system/monitoring/README.md`, puis vérifier
`kubectl -n monitoring get vmrules | grep postgres-continuite`.

## 3. Déclencher une sauvegarde à la demande

Avant une opération risquée (montée de version, migration lourde) :

```bash
cat <<YAML | kubectl apply -f -
apiVersion: postgresql.cnpg.io/v1
kind: Backup
metadata: { name: manuel-$(date +%Y%m%d-%H%M), namespace: postgres }
spec: { cluster: { name: postgres } }
YAML
kubectl -n postgres get backups -w     # phase → completed
```

## 4. Restaurer

CNPG ne restaure jamais « en place » : on crée un **nouveau** cluster qui
démarre depuis la sauvegarde (`bootstrap.recovery`), puis on le substitue à
l'ancien. Deux cas.

### 4.a Restauration d'exercice ou récupération d'une donnée (sans coupure)

Restaurer dans un cluster à part, à côté de la production, pour vérifier une
sauvegarde ou récupérer une table supprimée par erreur :

```bash
cat <<'YAML' | kubectl apply -f -
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata: { name: postgres-restore, namespace: postgres }
spec:
  instances: 1
  imageName: ghcr.io/cloudnative-pg/postgresql:17.12-system-bookworm   # = instance.yaml
  storage: { size: 20Gi, storageClass: local-path }
  bootstrap:
    recovery:
      source: origine
      # Facultatif : point dans le temps (UTC). Sans lui, jusqu'au dernier WAL.
      # recoveryTarget: { targetTime: "2026-12-15 10:00:00+00" }
  externalClusters:
    - name: origine
      barmanObjectStore:
        destinationPath: s3://postgres-backups/
        endpointURL: http://minio.minio.svc.cluster.local:9000
        serverName: postgres            # nom du cluster sauvegardé
        s3Credentials:
          accessKeyId:     { name: postgres-backup-s3, key: access-key }
          secretAccessKey: { name: postgres-backup-s3, key: secret-key }
YAML
kubectl -n postgres get cluster postgres-restore -w     # → Cluster in healthy state
```

Puis contrôler (bases présentes, quelques comptages, horodatage le plus récent
d'une table vivante), extraire ce qu'il faut avec `pg_dump` depuis
`postgres-restore-1`, et **supprimer** le cluster d'exercice
(`kubectl -n postgres delete cluster postgres-restore`). Ce cluster n'écrit pas
dans le seau (pas de section `backup`) : il ne pollue pas la sauvegarde.

### 4.b Reprise après perte de la base de production

1. **Geler les écritures** : mettre à l'échelle 0 les API consommatrices
   (ou laisser tomber si la base est déjà perdue). Noter l'heure.
2. **Relever le point de reprise** : dernier WAL archivé (`last_archived_time`
   si la base répond encore, sinon le plus récent objet de
   `postgres-backups/postgres/wals/`).
3. **Sortir le cluster d'Argo** pour qu'il ne recrée pas l'ancien à vide :
   suspendre la synchro auto de l'Application `platform` (UI Argo ou
   `kubectl -n argocd patch application platform --type merge -p '{"spec":{"syncPolicy":{"automated":null}}}'`).
4. **Supprimer** l'ancien `Cluster postgres` (et son PVC s'il est corrompu).
5. **Recréer** `postgres` avec `bootstrap.recovery` (même manifeste qu'au § 4.a
   avec `name: postgres`, plus la section `backup` d'origine **vers un nouveau
   `serverName`** ou un nouveau préfixe, par exemple
   `s3://postgres-backups/` avec `serverName: postgres-r1` : CNPG refuse
   d'archiver par-dessus l'historique dont il vient de repartir). Mêmes
   `parameters` et `enableSuperuserAccess` que dans `instance.yaml`.
6. Attendre `Cluster in healthy state`, contrôler les bases et les rôles
   (`\l`, `\du`) : rôles et mots de passe font partie de la sauvegarde ; les
   identifiants dynamiques Vault se recréent à la demande.
7. **Revenir à GitOps** : reporter dans `platform/instance.yaml` ce qui
   a changé (nouveau `serverName`/préfixe de sauvegarde ; le chart `platform`
   devra savoir l'exprimer, à défaut garder la synchro suspendue et ouvrir une
   tâche platform-patterns), puis réactiver la synchro auto.
8. **Rebrancher les applications** : remettre les API à l'échelle. Le service
   `postgres-rw.postgres` garde son nom : aucune `DATABASE_URL` ne change. Les
   applications qui gardent des connexions mortes (sans reconnexion) sont à
   redémarrer (`kubectl rollout restart`).
9. **Vault** : s'il a redémarré, le desceller (procédure hors bande) avant les
   applications à identifiants dynamiques, sinon leurs pods restent bloqués à
   l'initialisation.
10. Déclencher une base backup à la demande (§ 3) et noter dans le journal
    d'exploitation : heure de l'incident, point de reprise, durée totale.

## 5. Exercice de restauration (à chronométrer)

À faire une première fois dès que possible, puis chaque trimestre :

1. Noter l'heure de départ.
2. Dérouler le § 4.a jusqu'à `healthy`, sans `recoveryTarget`.
3. Contrôler une base applicative (par exemple `prolearning` : nombre de
   lignes de quelques tables `pl_`, horodatage le plus récent du journal).
4. Noter l'heure d'arrivée et l'écart entre la dernière écriture en production
   et la dernière ligne restaurée (RPO constaté).
5. Supprimer le cluster d'exercice.
6. Consigner les deux mesures ci-dessous.

| Date | Taille de la base | Durée de restauration | RPO constaté | Remarques |
|---|---|---|---|---|
| *à faire* | | | | |

Le RTO réel d'une reprise (§ 4.b) = durée de l'exercice + étapes 1 à 4 et
7 à 9 (environ 30 min si tout est prêt). Tant que la durée de l'exercice
dépasse 3 h, l'objectif de 4 h n'est pas tenu.
