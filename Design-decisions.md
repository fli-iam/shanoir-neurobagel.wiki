# Design decisions

## A sync never breaks a running node

Everything is downloaded and built in `state/staging/` first. The node is only stopped and reloaded once at least
one JSONLD is ready, and a study that fails to build keeps its previous JSONLD. A network error, a Keycloak problem
or a bad export leaves the node serving its last data, and the failure shows in the log and in `status`.

## GraphDB is rebuilt at every reload

A reload stops the node **with** its database (`compose down -v`) and starts it again: GraphDB loads the JSONLDs
of `data/` from scratch. The database holds nothing else, so there is no state to migrate or repair: the JSONLDs
are the truth, and `wipe` + `sync` always gets a node back.

## A reload only when something changed

The daily sync compares a hash of the downloaded files, the node settings and `BAGEL_IMAGE` with the last reload.
A day without changes costs a download and no restart. A new bagel version is part of the hash, so it rebuilds the
JSONLDs.

## `bagel create --strict`

Without `--strict`, an error in a study's imaging table still produces a JSONLD, with the phenotypic data only:
the node would lose the study's imaging without any error. With it, the study fails, keeps its previous JSONLD,
and the sync exits with `2`, which `status` shows.

## Everything in containers, pinned

bagel, the API, GraphDB and the proxy run from Docker images whose versions are set in the configs, never
`latest`. The VM needs only bash, git, curl, python3 and Docker, nothing installed per tool, and an upgrade is a
version change that can be tested and rolled back. `latest` of nginx-proxy is even a development build.

## One instance, one name

Everything of an instance comes from its name: the config `<name>.conf`, the folder `nodes/<name>/`, the Compose
project `shanoir_nb_<name>`. Instances cannot collide, and adding one (e.g. OFSEP) needs no change to the scripts.

## The configs stay out of git

The configs hold the Keycloak secret, so they are git-ignored (and `chmod 600`). The scripts write the recipes
`.env` from them at every sync: the config is the only place to edit. `update.sh` brings the new image versions of
the templates into them.

## The API stays on 127.0.0.1

Each node's API listens on `127.0.0.1:API_PORT` only, for the scripts and `query.py`. A public node is reached
through the proxy only, over HTTPS. GraphDB is never exposed. By default the nodes answer with counts only
(`NB_RETURN_AGG=true`) and hide small datasets (`NB_MIN_CELL_SIZE`).

## A proxy of its own

All public nodes share one proxy, run by `proxy.sh` from its own recipes clone in `proxy/`, rather than from the
recipes of one node. Only one program can listen on ports 80 and 443, and the proxy must not depend on which
instance was installed first, nor stop or lose its certificates when a node is stopped, wiped, uninstalled or
upgraded. Publishing another node is then only a config change. The README explains it in *Make a node public*.

## Secrets never on a command line

The Keycloak secret and the access tokens are passed to `curl` through stdin, never as arguments: anything in a
command line is visible to every user of the VM (`ps`).

## Releases chosen by hand

Not everybody writes Conventional Commits, so the version is not computed from commit messages: the bump is chosen
when releasing, and the notes come from the titles and labels of the pull requests. A release is also what gets
deployed to the VM, so choosing its moment matters more than automating it.

## Checks on every pull request

The checks run on every pull request, without a filter on the changed files, so that they can be required before
merging: a required check skipped by a filter would stay pending and block the merge. Each takes a few seconds.
