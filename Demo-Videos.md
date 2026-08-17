# Demo Videos

Three recorded walkthroughs. Two show the running system at its two layers - the Kubernetes view of what is actually scheduled, and the operator view Lattice ships for itself. The first shows something different and worth watching on its own terms: **how the work actually gets done**, recorded as a real ticket rather than reconstructed afterwards.

Each video is hosted on Google Drive. This wiki is public, so what controls who can watch is the sharing setting on each file, not this page.

---

## 1. Build it Yourself

### Watch

- **[Google Drive](https://drive.google.com/file/d/1Qb4m2nL8h6fO3yS9cd4rVQ6PiJng3aSK/view?usp=drive_link)**
- **[Youtube](https://youtu.be/oUPDgrWbkEU)**

**A ticket being worked end to end with Claude**, from picking the GitHub issue to the document that came out of it. The artifact produced is [docs/tour/build_it_yourself.md](https://github.com/TheBigBlooper/lattice/blob/main/docs/tour/build_it_yourself.md), the reconstruction guide, so the video and its output can be read against each other.

This is the part of the project that is hardest to convey in writing, because the protocol documents describe the loop and a recording shows it running: the ticket claimed before any code is touched, the deliverable confirmed before work starts, the branch cut off `dev`, and the gates deciding whether the change is finished rather than a judgement call.

Written companions: [section 7 of the tour](https://github.com/TheBigBlooper/lattice/blob/main/docs/tour/_index.md#7-how-a-change-actually-lands) for the shape of that loop, [team_workflow.md](https://github.com/TheBigBlooper/lattice/blob/main/docs/protocol/team_workflow.md) for the narrative version, and [CLAUDE.md](https://github.com/TheBigBlooper/lattice/blob/main/CLAUDE.md) for the rules the session is running under.

## 2. Pod Setup

### Watch

- **[Google Drive](https://drive.google.com/file/d/1J1xBZIKWC1e1xx_NmW3xVGLI65AGwLer/view?usp=drive_link)**
- **[Youtube](https://youtu.be/o6bsRN3tkF0)**

**The running cluster seen in [Headlamp](https://headlamp.dev/)** - what is actually scheduled, at the Kubernetes layer rather than through anything Lattice wrote about itself. Headlamp is a desktop viewer that reads your existing kubeconfig, so all three baseline clusters appear with no configuration.

**Docker Desktop cannot show you this, and it never will.** That is the thing worth taking away, because it looks like a fault and is not one. A `kind` cluster *is* a Docker container, so Docker Desktop lists the node - `hub-central-control-plane` and its siblings - while every pod inside runs under containerd, which the Docker daemon does not own and cannot see. Looking for your services there and finding nothing is expected.

What a baseline turns out to be, once it is running, is the claim made concrete: one complete independent cluster with its own services, broker, datastore, identity provider and database, three of them side by side and each discovering the other two.

For a quick text answer across all three clusters without opening anything:

```bash
./deploy/k8s/mesh-clusters.sh pods
```

Written companions: [DEVELOPMENT.md](https://github.com/TheBigBlooper/lattice/blob/main/DEVELOPMENT.md#headlamp-the-local-cluster-viewer) for installing Headlamp, why it was chosen over Lens, and the `k9s` and VS Code alternatives; [qa_protocol.md](https://github.com/TheBigBlooper/lattice/blob/main/docs/protocol/qa_protocol.md) for the local run that gets a stack into this state.

## 3. React Console

### Watch

- **[Google Drive](https://drive.google.com/file/d/1rsrF9MvPpROn-yxlb2yPLnjW8MTT637O/view?usp=drive_link)**
- **[Youtube](https://youtu.be/lGCZTK5p9HY)**

The operator view: one container per baseline, answering "is this baseline healthy?" before it answers "what is each service doing?". The cluster verdict leads, the per-service breakdown sits beneath it, and the discovered mesh takes the wider column beside it. Colour is never the only signal, so every state renders its colour, its glyph and its word.

Written companion: [docs/design/ui/](https://github.com/TheBigBlooper/lattice/blob/main/docs/design/ui/_index.md) for the visual direction and the decisions behind it.

---

## Then break it on purpose

The videos show the system working as well as when it is broken. Failures are triggered by running each of the scenarios below to assert a property rather than printing a log.

```bash
./deploy/k8s/mesh-clusters.sh scenario peer-lost
./deploy/k8s/mesh-clusters.sh scenario degraded
./deploy/k8s/mesh-clusters.sh scenario baseline-down
./deploy/k8s/mesh-clusters.sh scenario mesh-cut
./deploy/k8s/mesh-clusters.sh scenario loop-check
./deploy/k8s/mesh-clusters.sh scenario revoked-east
./deploy/k8s/mesh-clusters.sh scenario foreign-authority
```

Run them in an order that builds an argument rather than one at a time out of curiosity. 

The [demo runbook](https://github.com/TheBigBlooper/lattice/blob/main/docs/tour/demo_runbook.md) is that order, with what to watch on each, how long each recovery takes, and which properties a scenario **asserts** as against merely displays.

---

## Where to go next

- [Take the tour](https://github.com/TheBigBlooper/lattice/blob/main/docs/tour/_index.md) - what Lattice is and why it is built this way, including what is deliberately not built and not proven.
- [The docs hub](https://github.com/TheBigBlooper/lattice/blob/main/docs/README.md) - everything else, one or two clicks away.