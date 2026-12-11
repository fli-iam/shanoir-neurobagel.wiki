# Upgrading

The configs (`*.conf`), `nodes/` and `proxy/` are git-ignored: pulling the repository never touches them. The
image versions live in the configs, so a new version in a template (`node.conf.example`, `proxy.conf.example`)
reaches a config only when it is copied into it, by hand or by `update.sh`.

## Update the VM

Outside the sync times (`CRON_AT`), from the repository folder:

```bash
bash update.sh              # git pull, then the newer image versions of the templates into the configs
bash update.sh --apply      # same, then apply them now
```

`update.sh`:

1. stops if a sync is running;
2. runs `git pull --ff-only`, then goes on with the version it just pulled;
3. gives each config the versions (`*_IMAGE`, `*_TAG`) of its template **when they are newer**. It never
   downgrades, never switches to another image, never overrides a digest (`@sha256`) pin, and saves the old config
   as `<config>.bak`;
4. with `--apply`: `bash proxy.sh up` if `proxy.conf` changed, then a sync of each changed node. Without it, it
   prints these commands: the nodes get the new versions at their next daily sync anyway (the versions are part of
   the sync hash), but a changed `proxy.conf` waits for `bash proxy.sh up`.

The template versions are the ones the scripts of the same commit work with, so pulling and copying them go
together.

## Knowing that a new version exists

Every Monday, the *Pinned versions* workflow compares the image versions of the templates and of the CI tools with
their latest releases, and keeps one issue open, **Pinned versions behind their latest release**, while any is
behind. Before updating a pin, read the release notes of the new version: a breaking change may need a script
change, as below.

## Upgrades that need a script change

Some releases change how the scripts must call an image. Example: **bagelcli v0.12.0** replaced the `pheno` and
`bids` commands with a single `create` command, so `node.sh` had to change (PR #6). Such an upgrade goes in one
pull request with the script change and the new template version. After merging it, on the VM: `bash update.sh
--apply`, and check that each sync ends with `sync done`.

A sync refuses a `BAGEL_IMAGE` older than v0.12.0, so a config left behind fails safely: the node keeps running
on its last data.

## The recipes

Each node and the proxy run from a clone of [neurobagel/recipes](https://github.com/neurobagel/recipes), taken at
the latest recipes release **when installed** (`node.sh install`, `proxy.sh up`), and not updated afterwards: an
existing clone is reused as it is. There is no command to upgrade a recipes clone yet. The images of the API and
of the proxy are not tied to it: they follow `NB_NAPI_TAG`, `NGINX_PROXY_TAG` and `ACME_COMPANION_TAG`. The GraphDB
version and the `init_data` loader, however, come from the recipes clone.
