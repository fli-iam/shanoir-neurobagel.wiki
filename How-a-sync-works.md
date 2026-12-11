# How a sync works

`bash node.sh sync <instance>` runs every day from cron at `CRON_AT` (default 04:20), and can be run by hand at any
time. It is made so that **a failure never breaks a running node**: everything is downloaded and built aside
first, and the node is only touched once there is something valid to load.

## Steps

1. **Log and lock.** The output goes to `nodes/<instance>/state/node.log` (rotated to `node.log.1` past 5 MB), and
   the sync takes a lock: a second sync of the same instance stops with `another sync is running`.
2. **Checks.** The config must be valid, a public node needs the proxy to be running (`NB_proxynet` network),
   the node is installed if it is not yet, and `BAGEL_IMAGE` must support `bagel create` (bagelcli v0.12.0 or
   later). Any of these failing stops the sync before anything is downloaded.
3. **Download** into `state/staging/`:
   - an access token from Keycloak (`shanoir-ng` realm, client credentials of `NB_CLIENT_ID`);
   - from `<SHANOIR_URL>/shanoir-ng/studies/neurobagel/`: the list of exported studies (`studies`) and the data
     dictionary (`participants.json`);
   - for each study: `participants.tsv`, `dataset_description.json` and `imaging.tsv`, with a new token per study
     so that a slow download cannot make the next ones expire.

   The secret and the tokens never appear in a command line (they go through stdin).
4. **No study exported?** The node is stopped and its data removed. The sync ends there, successfully.
5. **Anything changed?** A hash of the downloaded files, the node settings (`NB_RETURN_AGG`, `NB_MIN_CELL_SIZE`,
   `NB_NAPI_TAG`, `NB_NAPI_DOMAIN`, `NB_NAPI_BASE_PATH`) and `BAGEL_IMAGE` is compared with the one of the last
   reload. Same hash and the API answers: nothing to do (unless `--force`).
6. **Build** one JSONLD per study, with the `BAGEL_IMAGE` container (never a bagel installed on the VM):
   - every subject of `imaging.tsv` must be in `participants.tsv`, otherwise the study fails;
   - `bagel create --strict` with the phenotypic files, plus the imaging table if the study has imaging rows;
   - `--strict`: an error in the imaging table fails the study, instead of a JSONLD without its imaging.

   A study that fails keeps its **previous JSONLD** if there is one, otherwise it is left out of the node. If no
   JSONLD at all could be built, the sync stops and the node stays as it was.
7. **Reload.** The node is stopped with its database (`compose down -v`), the new JSONLDs replace
   `nodes/<instance>/data/`, the recipes `.env` is rewritten from the config, and the node is started again.
   GraphDB is rebuilt from the JSONLDs at every start: it holds nothing else.
8. **Wait** until the API answers a real query (about 5 minutes at most: GraphDB loads the data first), record the new
   hash, and log the content of the node (datasets, subjects, modalities).

The inputs of the last reload are kept in `state/last/`, for debugging.

## Exit codes

| Code | Meaning | Node |
|---|---|---|
| `0` | Reloaded, or nothing to do | Up to date |
| `1` | Error (config, network, Keycloak, no JSONLD built, API not answering...) | Left as it was, except if the API did not answer after the reload |
| `2` | Reloaded, but some studies failed to build | Up, failed studies with their previous JSONLD or missing |

The log marks every sync with `======== sync start ========` and its end: `sync done`, `sync done WITH FAILURES:`
followed by the study ids, or `sync FAILED (exit N)`. `bash node.sh status <instance>` shows the last of these
lines and errors. See [Troubleshooting](Troubleshooting).

## Files of an instance

```
nodes/<instance>/
├── recipes/          neurobagel/recipes clone (latest tag at install), .env written from the config,
│                     GraphDB passwords (random, generated at install)
├── compose.local.yml public nodes only: keeps the API on 127.0.0.1:API_PORT
├── data/             the JSONLDs the node loads, one per study (study-<id>.jsonld)
└── state/            private (700)
    ├── node.log      sync log
    ├── inputs.sha256 hash of the last reload
    ├── last/         inputs of the last reload
    ├── staging/      work folder of the current sync
    └── .lock
```
