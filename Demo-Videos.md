# Demo Videos

Three recorded walkthroughs of Lattice, in the order that builds an argument: how the thing is constructed, how it runs, and what an operator actually sees.

Each video is hosted on Google Drive. This wiki is public, so what controls who can watch is the sharing setting on each file, not this page.

---

## 1. Build it Yourself

**[Watch](https://drive.google.com/file/d/1Qb4m2nL8h6fO3yS9cd4rVQ6PiJng3aSK/view?usp=drive_link)**

The reconstruction path: what has to exist before what, and why the order is not a matter of taste. The parent build and its quality gates come first because a gate adopted against an empty reactor is green by construction and the same gate adopted against a finished one is a sweep of every file. Then the versioned contract, the shared runtime, the first vertical slice, the mesh, identity, the console, and the chart.

Written companion: [docs/tour/build_it_yourself.md](https://github.com/TheBigBlooper/lattice/blob/dev/docs/tour/build_it_yourself.md), which carries the stage-by-stage acceptance checks, the pinned-version manifest, and the register of files that are sources rather than derivatives of any document.

## 2. Pod Setup

**[Watch](https://drive.google.com/file/d/1J1xBZIKWC1e1xx_NmW3xVGLI65AGwLer/view?usp=drive_link)**

Standing the system up: three `kind` clusters, one baseline each, installed with the same Helm chart a customer receives. A baseline is a complete independent cluster, with its own broker, datastore, identity provider and database, and the three discover each other across a real cluster boundary.

The commands are the four in the tour:

```bash
./deploy/certs/issue-certs.sh
./deploy/k8s/mesh-clusters.sh up
./deploy/k8s/mesh-clusters.sh images
./deploy/k8s/mesh-clusters.sh deploy
./deploy/k8s/mesh-clusters.sh seed
```

Written companions: [DEVELOPMENT.md](https://github.com/TheBigBlooper/lattice/blob/dev/DEVELOPMENT.md) for machine setup, and [docs/protocol/qa_protocol.md](https://github.com/TheBigBlooper/lattice/blob/dev/docs/protocol/qa_protocol.md) for the full local run.

## 3. React Console

**[Watch](https://drive.google.com/file/d/1rsrF9MvPpROn-yxlb2yPLnjW8MTT637O/view?usp=drive_link)**

The operator view: one container per baseline, answering "is this baseline healthy?" before it answers "what is each service doing?". The cluster verdict leads, the per-service breakdown sits beneath it, and the discovered mesh takes the wider column beside it. Colour is never the only signal, so every state renders its colour, its glyph and its word.

Written companion: [docs/design/ui/](https://github.com/TheBigBlooper/lattice/blob/dev/docs/design/ui/_index.md) for the visual direction and the decisions behind it.

---

## Then break it on purpose

The videos show the system working. The more useful exercise is watching it fail, because each scenario asserts a property rather than printing a log:

```bash
./deploy/k8s/mesh-clusters.sh scenario peer-lost
./deploy/k8s/mesh-clusters.sh scenario degraded
./deploy/k8s/mesh-clusters.sh scenario baseline-down
./deploy/k8s/mesh-clusters.sh scenario mesh-cut
./deploy/k8s/mesh-clusters.sh scenario loop-check
./deploy/k8s/mesh-clusters.sh scenario revoked-east
./deploy/k8s/mesh-clusters.sh scenario foreign-authority
```

Run them in an order that builds an argument rather than one at a time out of curiosity. The [demo runbook](https://github.com/TheBigBlooper/lattice/blob/dev/docs/tour/demo_runbook.md) is that order, with what to watch on each, how long each recovery takes, and which properties a scenario **asserts** as against merely displays.

---

## Where to go next

- [Take the tour](https://github.com/TheBigBlooper/lattice/blob/dev/docs/tour/_index.md) - what Lattice is and why it is built this way, including what is deliberately not built and not proven.
- [The docs hub](https://github.com/TheBigBlooper/lattice/blob/dev/docs/README.md) - everything else, one or two clicks away.
