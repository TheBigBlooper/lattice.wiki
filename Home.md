<div align="center">

<img src="https://raw.githubusercontent.com/TheBigBlooper/lattice/dev/ui/status-console/public/lattice.png" width="120" alt="lattice" />

<h1>Lattice</h1>

<p><em>Interoperable clusters, federated by contract</em></p>

<p>
  <img src="https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Vert.x_5.1-782A90?style=for-the-badge&logo=eclipsevertdotx&logoColor=white" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
  <img src="https://img.shields.io/badge/React_19-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/License-0BSD-16A34A?style=for-the-badge&logo=opensourceinitiative&logoColor=white" />
</p>

</div>

---

A Java 21 and Vert.x 5 microservice platform where **a cluster is the unit of everything**. Every service in one Kubernetes cluster is a versioned **baseline**; separate baselines discover each other over an Apache Artemis mesh; and each keeps its own Elasticsearch data model, possibly divergent from its peers, while staying interoperable with them.

That last clause is the interesting one, and most of what is written here is about what it costs.

> **This wiki links; it does not restate.** Every rule, decision and interface is defined exactly once in the repository, and a second copy here would drift from it silently. So the wiki carries the two things the repository does not - the [demo videos](https://github.com/TheBigBlooper/lattice/wiki/Demo-Videos) and this entry point - and routes everything else to its source.

---

## Start here

| If you want to | Go to |
|----------------|-------|
| **Watch it, before reading anything** | [Demo Videos](https://github.com/TheBigBlooper/lattice/wiki/Demo-Videos) - the running cluster in Headlamp, the operator console, and a ticket being worked end to end with Claude |
| **Understand the system and judge whether it holds up** | [The tour](https://github.com/TheBigBlooper/lattice/blob/dev/docs/tour/_index.md) |
| **Run three federating baselines on your own machine** | [DEVELOPMENT.md](https://github.com/TheBigBlooper/lattice/blob/dev/DEVELOPMENT.md), then the tour's [Run it yourself](https://github.com/TheBigBlooper/lattice/blob/dev/docs/tour/_index.md#5-run-it-yourself) |
| **Break it on purpose and see what it claims** | [The demo runbook](https://github.com/TheBigBlooper/lattice/blob/dev/docs/tour/demo_runbook.md) |
| **Rebuild it from nothing** | [Build it yourself](https://github.com/TheBigBlooper/lattice/blob/dev/docs/tour/build_it_yourself.md) |
| **Find a specific rule or decision** | [The docs hub](https://github.com/TheBigBlooper/lattice/blob/dev/docs/README.md) |

---

## The four decisions worth knowing first

**A cluster is a versioned baseline.** Not a collection of independently versioned services, but one reproducible unit: a known-good set of services and REST endpoints that ship together, installed as one Helm release.

**Federation, not clustering.** Every baseline runs its own Artemis broker, joined to its peers by broker federation. A joining baseline configures its peers, so **no existing baseline is edited, restarted or redeployed when a new one arrives**. Onboarding cost is linear and paid by the joiner rather than quadratic across everyone already running.

**Nothing crosses the mesh but discovery.** No work, no documents, no translation. An operator who needs to act on another baseline is redirected to that baseline's own console and authenticates there. The trade is deliberate: a baseline can change its data model without coordinating with anyone, and the failure mode of divergence becomes "you have to click through" rather than "data was silently mistranslated".

**Delivered, not hosted.** A baseline ships as exported image archives plus the Helm chart, and the customer runs the clusters. There is no Lattice registry and no Lattice-hosted cluster, which is what makes an air-gapped install a normal case rather than a special one.

Each of these is a numbered entry in [locked_decisions.md](https://github.com/TheBigBlooper/lattice/blob/dev/docs/reference/locked_decisions.md), which is append-only: a superseded decision is struck by a later one rather than edited away, so the reasoning that was rejected stays readable alongside the reasoning that won.

---

## What is not built, and what is not proven

Kept near the top rather than buried, because it is the most useful section for judging a project.

- **The mesh has crossed a cluster boundary, not a network one.** Three `kind` clusters share one Docker bridge and reach each other by name. What is proven is that raw-TCP mutual TLS and the announce protocol survive a boundary between separate Kubernetes clusters. What is not proven is addressing and reachability: no network address translation, no firewall, no routable address.
- **Hosting is deliberately not chosen.** Nothing yet needs to be reachable from outside a developer's machine.
- **Metrics exist and the console reads them; nothing collects them.** Every service serves Prometheus exposition on its own management port, and the console's Metrics view reads them through a guarded contract operation. There is no scraper, no storage, no alerting, and nothing that remembers.
- **There is no production environment.** The environment map has dev and prod columns; only local is real.
- **One accessibility bar is knowingly not met.** The light theme's `degraded` label clears 3:1 but not the 4.5:1 that WCAG AA requires, because no colour in Material's orange ramp does. It is recorded as a regression rather than dressed up as an equivalent threshold, and bounded by a rule that holds everywhere on this console: colour is never the sole indicator, so every state renders its colour, its glyph **and** its word.

The full list, with the measurements behind each, is [section 6 of the tour](https://github.com/TheBigBlooper/lattice/blob/dev/docs/tour/_index.md#6-what-is-not-built-and-what-is-not-proven).

---

## How the work is done

Tickets are GitHub issues ranked by a priority label, built test-first on a branch off `dev`. A founder builds and runs the branch on the three-baseline stack **before any pull request exists**, which is the opposite of the usual order and deliberate: a pull request opened early invites review of something nobody has run. `main` advances only by fast-forward.

The reason the commit messages are long is that this project treats **why** as the durable artifact. A diff shows what changed; the reasoning is what stops the same question being re-litigated in three months.

The loop is easier to watch than to read about: the [first demo video](https://github.com/TheBigBlooper/lattice/wiki/Demo-Videos) is a real ticket worked end to end with Claude, and the document it produced is in the repository, so the recording and its output can be read against each other.

Detail: [team_workflow.md](https://github.com/TheBigBlooper/lattice/blob/dev/docs/protocol/team_workflow.md) · [core_protocol.md](https://github.com/TheBigBlooper/lattice/blob/dev/docs/protocol/core_protocol.md)

---

## License

[0BSD](https://github.com/TheBigBlooper/lattice/blob/dev/LICENSE) - use it for anything, commercially or otherwise, with or without modification, with no conditions at all. Not even the copyright notice has to travel with copies.