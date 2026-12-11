# Troubleshooting

## Where to look

| Command | Shows |
|---|---|
| `bash node.sh status <instance>` | Public or local, containers, listening ports, cron entry, the last sync lines and errors |
| `grep -E '======== sync\|ERROR' nodes/<instance>/state/node.log \| tail` | The recent syncs and their errors |
| `less nodes/<instance>/state/node.log` | The full sync log |
| `bash node.sh logs <instance>` | Last logs of the `init_data`, `graph` and `api` containers |
| `bash proxy.sh status` | Proxy containers, and the HTTP code of each public node (`200` = OK) |
| `bash proxy.sh logs` | nginx-proxy and acme-companion logs (routing, certificates) |
| `python3 query.py <instance>` | What the node answers |

Run them from the repository folder on the VM. Fix the cause, then run `bash node.sh sync <instance>` by hand
to check: it ends with `sync done`.

## The sync

### `sync FAILED (exit 1)`

The node was left as it was. The `ERROR:` line just above says why:

| Error | Cause and fix |
|---|---|
| `set ... in <instance>.conf` | A missing or invalid config value: see the README, *Configuration* |
| `token request failed`, with a `Keycloak:` line | Keycloak refused the client: wrong `NB_CLIENT_ID` or `NB_CLIENT_SECRET`, client disabled, or *service accounts* off |
| `token request failed`, no `Keycloak:` line | Shanoir is unreachable from the VM: check `SHANOIR_URL` and the network |
| `could not list the exported studies`, `... download failed` | Shanoir answered with an error: the client may lack access to `/shanoir-ng/studies/neurobagel/*`, or Shanoir is down |
| `BAGEL_IMAGE ... has no 'bagel create'` | The config still pins a bagelcli older than v0.12.0: set `neurobagel/bagelcli:v0.12.0` or later, or run `bash update.sh` |
| `no JSONLD could be built` | Every study failed: see the `study <id>` lines (next section) |
| `public node ... but the proxy is not running` | Start it: `bash proxy.sh up`, or empty `NB_NAPI_DOMAIN` to run the node locally |
| `API did not answer` | The node did not come up after the reload: `bash node.sh logs <instance>` (GraphDB memory, a JSONLD it cannot load) |
| `another sync is running` | Wait for it to end. A lock left by a killed sync is released with its process: nothing to clean |
| `unexpected failure at line N` | A command failed outside the expected cases: the line and the command are in the message |

### `sync done WITH FAILURES: <id>(previous kept) <id>(missing)` (exit 2)

The node was reloaded, but these studies could not be built. `previous kept`: the study is still on the node,
with its data of the last successful build. `missing`: the study is not on the node.

Look for `study <id>` in the log:

| Log | Cause |
|---|---|
| `imaging subjects missing from participants.tsv: ...` | The imaging table lists subjects that are not in the phenotypic table: an export problem on the Shanoir side |
| `ERROR` lines of bagel (e.g. `The BIDS table does not match the expected schema`) | The exported files do not match what bagel expects: the message names the file and the problem |

The downloaded files of the failed sync are in `nodes/<instance>/state/staging/studies/study-<id>/`, to reproduce
the problem.

### The sync did not run

`bash node.sh status <instance>` must show the cron entry. If the log has no new `sync start` line:

- cron entry missing: `bash node.sh cron-install <instance>`;
- docker needs a password: cron cannot type it. Add the user to the `docker` group, or allow `sudo -n docker`
  (`cron-install` checks this).

## A public node

`bash proxy.sh status` shows the HTTP code of `POST /datasets` for each public node:

| Result | Cause and fix |
|---|---|
| `200` | Fine. If query.neurobagel.org still does not show it, check its entry in the [public nodes list](https://github.com/neurobagel/menu/blob/main/node_directory/neurobagel_public_nodes.json) |
| no node listed | The node does not set `NB_NAPI_DOMAIN`, or was not synced since: `bash node.sh sync <instance> --force` |
| `no answer:` and a certificate error | No certificate yet: the first one can take a few minutes. Otherwise `bash proxy.sh logs`: the DNS entry must point to the VM, and port 80 must be open from the internet |
| `no answer:` and `Could not resolve host` | The DNS entry of the domain is missing |
| `502` / `503` | The proxy runs, but the node does not answer: check the node (`bash node.sh status <instance>`) |

`bash proxy.sh up` refuses to start when ports 80 or 443 are already used on the VM (another web server):
free them.

## `git pull` or `update.sh`

| Message | Cause and fix |
|---|---|
| `divergent branches`, or `Not possible to fast-forward` | The VM has commits that are not on GitHub (or GitHub's history was rewritten). List them: `git log --oneline origin/main..main`. If they all exist on GitHub under other ids, keep a copy (`git branch backup/vm-main main`) and `git reset --hard origin/main`: the configs, `nodes/` and `proxy/` are git-ignored and stay |
| `a sync is running` | `update.sh` waits for no sync: try again later |
| `<config>: ... kept` | `update.sh` did not change that version on purpose (newer, another image, digest pin): nothing to do unless it is wrong |
