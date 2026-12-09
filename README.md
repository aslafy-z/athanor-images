# athanor-images

Container images for [Athanor](https://git.u2p.network/u2p/u2p-node)
(u2p-node, the U2P indexer and curator node on Nostr) and its
[curator](https://git.u2p.network/u2p/u2p-curator). Upstream publishes no
image: its CI builds one for its own tests and never pushes it.

Nothing of upstream lives here. `.github/workflows/build.yaml` fetches the
sources at build time and builds them with upstream's own Containerfiles:

| Image | Built from | Tags |
|---|---|---|
| `ghcr.io/<owner>/athanor` | `u2p-node`, `containers/Containerfile` (frontend + backend) | `<u2p-node commit>`, `latest` |
| `ghcr.io/<owner>/athanor-curator` | `u2p-curator` at the commit u2p-node's `curator` submodule pins, `Dockerfile` | `<curator commit>`, `latest` |

It runs daily and builds `main` when its head has no image yet. Run it by hand
(Actions → build → Run workflow) to build another branch, tag or commit;
`latest` only ever follows `main`. Deploy by commit tag, not `latest`.

`linux/amd64` only. Both projects are GPL-3.0: the sources for each image are
the upstream commit its tag names.

A package pushed from a private repository is private. Make both packages
public once (Package settings → Change visibility), or give the cluster a pull
secret.
