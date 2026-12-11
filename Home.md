# shanoir-neurobagel

This repository runs one [Neurobagel](https://neurobagel.org) node per Shanoir instance (e.g. **Neurinfo**,
**OFSEP**) on one VM, fed every day from Shanoir, and can publish the nodes over HTTPS so that the public query
tool, [query.neurobagel.org](https://query.neurobagel.org), searches them.

```
 Shanoir instance                       VM (this repository)                          Internet
┌──────────────────┐  daily, by cron  ┌──────────────────────────────────────┐
│ Keycloak         │◄─── token ───────┤ node.sh sync <instance>              │
│ /studies/        │                  │   downloads the exported studies     │
│   neurobagel/*   ├─── TSV, JSON ───►│   bagel create → JSONLD per study    │
└──────────────────┘                  │   reloads the node if anything       │
                                      │   changed                            │
                                      │                                      │
                                      │ node of <instance>                   │
                                      │   GraphDB + Neurobagel API           │
                                      │   on 127.0.0.1:API_PORT              │
                                      │          ▲                           │
                                      │          │ public nodes only         │
                                      │ proxy.sh: nginx-proxy + Let's Encrypt├──► https://<domain>/<path>/
                                      └──────────────────────────────────────┘      ▲
                                                                                    │
                                                                     query.neurobagel.org
```

The [README](https://github.com/fli-iam/shanoir-neurobagel#readme) is the reference to install a node, publish
it, configure it, and for every command. This wiki covers the rest:

| Page | For |
|---|---|
| [How a sync works](How-a-sync-works) | What the daily sync does, step by step, and what it keeps when something fails |
| [Troubleshooting](Troubleshooting) | Where to look and what to do when a sync fails or a public node does not answer |
| [Upgrading](Upgrading) | Updating the scripts and the image versions on the VM |
| [Development and releases](Development-and-releases) | Pull requests, the checks and how to run them locally, releases |
| [Design decisions](Design-decisions) | Why things are done the way they are |

## The pieces

| On the VM | Role |
|---|---|
| `node.sh` | Installs, syncs and manages the node of one instance |
| `proxy.sh` | Runs the HTTPS proxy shared by all public nodes |
| `update.sh` | Pulls the scripts and updates the image versions of the configs |
| `query.py` | Queries the local nodes, for checks |
| `<instance>.conf`, `proxy.conf` | Configs, with the Keycloak secret: git-ignored |
| `nodes/<instance>/` | Everything generated for an instance: recipes clone, JSONLDs, logs |
| `proxy/` | The proxy's own recipes clone |

Each node is the official [neurobagel/recipes](https://github.com/neurobagel/recipes) deployment (GraphDB, the
`init_data` loader and the Neurobagel API), run as its own Docker Compose project, `shanoir_nb_<instance>`.
