# midpoint-ops

How to run [midPoint](https://evolveum.com/midpoint/) as a service: deploy it, see what it does,
be told when it needs somebody, and fix the usual things with a playbook that shows its plan and
waits for a person before it changes anything.

This repository is the map. The parts live in their own repositories, each with its own
documentation and a list of what was tested. Everything on this page runs, on midPoint 4.11.2:
one midPoint in Kubernetes, one on a plain server, and the public demo watched from outside.

A community project. Not made, endorsed or supported by Evolveum.

## At a glance

| | |
|---|---|
| **3 midPoints, one monitoring** | one in Kubernetes, one on a server that pushes its metrics from outside the cluster, and the public demo |
| **7 dashboards, 28 alert rules** | from "is it up" to "which reconciliation is late" and "how fast does the disk fill" |
| **0 changes to midPoint** | the exporter reads the REST API and the actuator: no agent, no extra jar, no restart |
| **405 REST requests** | a Postman collection of every operation the REST controllers of 4.11 define |
| **Under 10 minutes** | from a full disk to a clean one: alert, plan, approval by a person, clean-up, check. midPoint kept running |

## The whole picture

```mermaid
flowchart LR
  subgraph fleet["midPoint, wherever it runs"]
    direction TB
    k8s["in Kubernetes<br/>Helm chart, Argo CD"]
    vm["on a server<br/>OpenTofu, Ansible"]
    ext["somewhere else<br/>behind a firewall"]
  end
  subgraph see["See"]
    direction TB
    exp["midpoint-exporter<br/>REST API, actuator"]
    prom[("Prometheus")]
    graf["Grafana<br/>7 dashboards"]
  end
  subgraph act["Act"]
    direction TB
    am["Alertmanager"]
    asc["Ascender (AWX)<br/>plan, approval, run"]
  end
  person(["on-call person"])

  k8s --> exp
  vm --> exp
  ext --> exp
  exp -- "scraped or pushed" --> prom
  prom --> graf
  prom -- "28 alert rules" --> am
  am -- "e-mail, SMS" --> person
  am -- "disk alert" --> asc
  person -- "reads the plan, approves" --> asc
  asc -- "Ansible over SSH" --> vm

  classDef cMp fill:#2563eb,stroke:#1e40af,color:#ffffff
  classDef cObs fill:#059669,stroke:#047857,color:#ffffff
  classDef cResp fill:#d97706,stroke:#b45309,color:#ffffff
  classDef cHuman fill:#7c3aed,stroke:#6d28d9,color:#ffffff
  class k8s,vm,ext cMp
  class exp,prom,graf cObs
  class am,asc cResp
  class person cHuman
```

Blue is midPoint, green is what watches it, orange is what reacts, purple is a person. The same
colours are used in the diagrams below.

## The parts

| Repository | What it is | State |
|---|---|---|
| [midpoint-helm](https://github.com/lukas-pastva/midpoint-helm) | Helm chart: midPoint in a StatefulSet, PostgreSQL bundled or external, passwords generated in the cluster, probes, restricted security context | chart 0.1.0, runs under Argo CD |
| [midpoint-ansible](https://github.com/lukas-pastva/midpoint-ansible) | midPoint on a plain server: OpenTofu for the machine, Ansible for PostgreSQL, midPoint, a TLS proxy, monitoring, and three playbooks for a disk that is filling up | one server installed from nothing, playbooks rehearsed on it |
| [midpoint-exporter](https://github.com/lukas-pastva/midpoint-exporter) | Prometheus exporter in Go: probes, JVM and Tomcat, nodes, resources, tasks, counts of objects, open approvals. Scraped, or pushing by remote write from a network Prometheus cannot reach | v0.2.1, binaries, image, chart |
| [midpoint-grafana-dashboards](https://github.com/lukas-pastva/midpoint-grafana-dashboards) | Seven dashboards (one for the whole fleet, six for one midPoint) and 28 alert rules with unit tests, generated from one script | v0.3.1 |
| [midpoint-postman](https://github.com/lukas-pastva/midpoint-postman) | Postman collection of the whole REST API of midPoint 4.11, safe to run as a whole | 405 requests, run against 4.11.2 |

Around them, used as they come: [Argo CD](https://argo-cd.readthedocs.io/),
[kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack),
[Ascender](https://github.com/ctrliq/ascender) (a maintained fork of AWX), Argo Events for the
alert hook, OpenLDAP.

## Two ways to run midPoint

```mermaid
flowchart TB
  subgraph kube["In Kubernetes: midpoint-helm"]
    direction TB
    ing["Ingress"] --> sts["midPoint, StatefulSet<br/>probes on the health endpoint<br/>non-root, restricted"]
    prep["init container<br/>waits for the database,<br/>ninja creates the schema"] -.-> sts
    sts --> kpg[("PostgreSQL<br/>bundled or external")]
    job["one-time Job<br/>generates the passwords"] -.-> ksec["Secret<br/>never in Git"]
    ksec -.-> sts
  end
  subgraph srv["On a server: midpoint-ansible"]
    direction TB
    proxy["nginx with TLS<br/>for one named caller"] --> mp["midPoint<br/>systemd service"]
    mp --> vpg[("PostgreSQL 16")]
    mp -.- fs1["own file system<br/>config, keystore, logs"]
    vpg -.- fs2["own file system<br/>database"]
    mon["exporter, node_exporter,<br/>Prometheus agent"] --> mp
  end

  classDef cMp fill:#2563eb,stroke:#1e40af,color:#ffffff
  classDef cObs fill:#059669,stroke:#047857,color:#ffffff
  classDef cStore fill:#475569,stroke:#334155,color:#ffffff
  class sts,mp cMp
  class mon cObs
  class kpg,vpg,fs1,fs2,ksec cStore
```

- **Kubernetes.** `helm install` gives a working midPoint with generated passwords. The chart
  adds what the upstream manifests leave to the operator: health probes, an init container that
  fails when the schema could not be created, a heap that matches the memory limit, a security
  context that passes the `restricted` Pod Security Standard.
- **A server.** One command for the machine, one for everything on it. Logs and database sit on
  separate file systems, so a log that runs wild cannot stop PostgreSQL. Nothing but SSH is open;
  midPoint is reached through a tunnel or through one named proxy.

## Seeing it: one monitoring for many midPoints

```mermaid
flowchart LR
  subgraph near["A network Prometheus can reach"]
    direction TB
    mp1["midPoint"]
    e1["exporter"]
    e1 -- "REST API, actuator" --> mp1
  end
  subgraph far["A DMZ, a customer's network"]
    direction TB
    mp2["midPoint and its server"]
    e2["exporter, node_exporter,<br/>Prometheus agent"]
    e2 -- "REST API, actuator" --> mp2
  end
  prom[("Prometheus<br/>also a remote-write receiver")]
  graf["Grafana<br/>filter by instance, env, country"]

  prom -- "pull: scrapes the exporter" --> e1
  e2 -- "push: remote write over HTTPS,<br/>connections go out only" --> prom
  prom --> graf

  classDef cMp fill:#2563eb,stroke:#1e40af,color:#ffffff
  classDef cObs fill:#059669,stroke:#047857,color:#ffffff
  class mp1,mp2 cMp
  class e1,e2,prom,graf cObs
```

- **Pull and push side by side.** A midPoint that Prometheus cannot reach sends its metrics
  itself. The receiver is one exact path behind HTTP Basic, with a login per midPoint.
- **Told apart by labels only:** `instance` is the name of a midPoint, `env` and `country` group
  the fleet. One dashboard compares all of them, six go into one.
- **What the alerts cover:**

  | Group | Examples |
  |---|---|
  | Is it there | down, REST not answering, metrics missing, restarted |
  | Is it doing its work | a node not checking in, the scheduler stopped, a resource down, a task failed or overdue, an approval waiting too long |
  | Is it close to a limit | requests failing or slow, request threads, heap, garbage collection, open files, disk |
  | The server under it | file system 80 % full, 90 % full, full within a day at the current rate |
  | The monitoring itself | midPoint refuses the exporter's login, a collector fails, pushed samples are dropped |

- **Who is told:** warnings and criticals by e-mail, criticals also by SMS, in working hours
  only and never for the demo environment.

## From an alert to a clean disk

Two things on a midPoint server grow without end: the logs and the audit records. The runbook
for a full disk is three playbooks in
[midpoint-ansible](https://github.com/lukas-pastva/midpoint-ansible#when-a-disk-fills-up): a
report, a clean-up of logs, a clean-up of audit records older than the agreed retention. This is
what happens when the alert fires, as it ran on 29 December 2026:

```mermaid
sequenceDiagram
  autonumber
  participant S as midPoint server
  participant P as Prometheus
  participant A as Alertmanager
  participant H as Alert hook
  participant W as Ascender workflow
  actor O as On-call person

  S->>P: file system of the logs is 91 % full
  P->>A: MidpointHostDiskAlmostFull, after its 5 minutes
  par people are told
    A->>O: SMS and e-mail
  and the plan is prepared
    A->>H: webhook
    H->>W: start the workflow for logs, for this server only
    W->>S: plan in check mode, nothing changes
    S-->>W: 11 rotated logs older than 3 days, 2640 MB
    H->>O: e-mail, the plan waits for your approval
  end
  O->>W: reads the plan and approves
  W->>S: deletes the 11 files, then checks services and health
  S-->>W: 3 % full, midPoint up, never restarted
  P->>A: resolved
  A->>O: e-mail, resolved
```

The alert waited its six minutes to be sure; from its firing to a clean disk it took three more.
The workflow is the same whether an alert starts it or a person does:

```mermaid
stateDiagram-v2
  direction LR
  [*] --> Plan: an alert or a person starts it
  Plan --> Stopped: nothing safe to delete, or a guard refuses
  Plan --> Waiting: the plan is ready
  Waiting --> Run: a person approves
  Waiting --> Stopped: denied, or one hour passes
  Run --> Checked: services up, midPoint healthy
  Stopped --> [*]
  Checked --> [*]
```

**Who may do what**

| Who | May | May not |
|---|---|---|
| The alert | start the plan for the one server it names, with the token of a user whose only right is *Execute* on the two workflows | approve or deny, start anything else, see credentials or the inventory |
| The on-call person | read the plan, approve or deny | |
| The workflow | run the three playbooks over SSH, with a key the server accepts from one address | whatever the playbooks refuse, below |

**What the playbooks refuse to do** is the point of them: the live log is never deleted, only
emptied in place after its end is saved elsewhere; nothing in the PostgreSQL data directory is
touched; no audit record younger than the retention goes; no `VACUUM FULL`; the deleting stops
when free space falls instead of growing; and midPoint is not restarted.

The two pieces of glue, in short. Alertmanager sends the disk alert to one more receiver and
keeps telling people:

```yaml
routes:
  - receiver: midpoint-ascender                # starts the workflow
    matchers: ['alertname = "MidpointHostDiskAlmostFull"']
    group_by: [instance, mountpoint]           # one notification: one server, one file system
    repeat_interval: 6h
    continue: true                             # e-mail and SMS still go out
```

The hook picks the workflow by the alert's `mountpoint`, starts it for the alert's `instance`
and nothing else, and does not start a second one while the first runs or waits:

```bash
curl -X POST "$ASCENDER/api/v2/workflow_job_templates/$ID/launch/" \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"limit": "midpoint.example.com"}'
```

## Identities: midPoint feeds the tools the team uses

```mermaid
flowchart LR
  mp["midPoint<br/>people and roles"] -- "LDAP connector:<br/>accounts, groups, passwords" --> ldap[("OpenLDAP")]
  eng(["engineer"]) -- "signs in" --> dex["Dex in Argo CD<br/>LDAP connector"]
  dex -- "looks up" --> ldap
  dex -- "groups become roles" --> argo["Argo CD<br/>admin or read-only"]

  classDef cMp fill:#2563eb,stroke:#1e40af,color:#ffffff
  classDef cHuman fill:#7c3aed,stroke:#6d28d9,color:#ffffff
  classDef cStore fill:#475569,stroke:#334155,color:#ffffff
  class mp cMp
  class eng cHuman
  class ldap,dex,argo cStore
```

midPoint is not a login server; it decides who exists and what they belong to, and writes that
into the systems that need it. Here a role in midPoint creates an LDAP account and puts it into a
group, and the group is a role in Argo CD. Take the role away and the access is gone.

## How it is delivered

```mermaid
flowchart LR
  git["Git<br/>charts and values"] --> argo["Argo CD<br/>app of apps"]
  argo --> apps["midPoint, exporter, Prometheus,<br/>dashboards, Ascender, OpenLDAP"]
  vault["password manager"] --> op["operator in the cluster"] --> sec["Secrets"]
  sec --> apps
  tofu["OpenTofu"] --> infra["server, disk, firewall, DNS"]
  ans["Ansible"] --> onvm["midPoint on the server"]
  infra --> onvm

  classDef cMp fill:#2563eb,stroke:#1e40af,color:#ffffff
  classDef cStore fill:#475569,stroke:#334155,color:#ffffff
  class apps,onvm cMp
  class git,vault,sec cStore
```

- **Everything is in Git,** the cluster side as charts and values under Argo CD, the server side
  as OpenTofu and Ansible. The cluster's own repository is private; what matters from it is on
  this page.
- **No password is in Git.** Secrets come from a password manager through an operator, or are
  generated in place and never rendered into a manifest.
- **Closed by default.** Each namespace accepts connections from itself and from the ingress
  controller, on the one port that needs it. Web interfaces sit behind a sign-in at the ingress;
  the server accepts SSH from named addresses.
- **A running midPoint is not restarted by accident.** A change is synchronised one object at a
  time after its difference has been read.

## What was proven, and what was not

Each repository ends with a *Tested* section that says what ran, against what, and what did not.
In short:

| | Proven on a running midPoint 4.11.2 |
|---|---|
| Helm chart | installed and kept by Argo CD, passwords generated in the cluster |
| Server | installed from nothing in under five minutes, survives a reboot, a second run changes nothing |
| Exporter | pull and push, three midPoints in one Prometheus, every collector |
| Dashboards and alerts | every query against real data, rules unit-tested, disk alerts fired for real and were delivered |
| Postman collection | 325 requests sent in one run, none failed |
| Disk playbooks | logs and audit clean-up rehearsed with made-up data, every guard tried |
| Alert to approval to clean-up | the run in the diagram above |
| LDAP | a role in midPoint created the account, the group membership and the password in OpenLDAP |

Not there yet, or not proven: backups with a restore that is tried regularly, an upgrade of
midPoint by playbook, more than one node of midPoint, the logs in one place, the audit clean-up
started by an alert, an approval that runs out of its hour, and the sign-in to Argo CD with an
account that midPoint created (wired, not yet tried end to end).

## Licence

[MIT](LICENSE)
