# midpoint-ops

How to run [midPoint](https://evolveum.com/midpoint/) as a service: deploy it, see what it does,
be told when it needs somebody, fix the usual things with a playbook that shows its plan and
waits for a person before it changes anything, and get it back when it is lost, from backups
that are restored every week to prove they can be.

This repository is the map. The parts live in their own repositories, each with its own
documentation and a list of what was tested. Everything on this page runs, on midPoint 4.11.2:
one midPoint in Kubernetes, one on a plain server, and the public demo watched from outside.

A community project. Not made, endorsed or supported by Evolveum.

## At a glance

| | |
|---|---|
| **3 midPoints, one monitoring** | one in Kubernetes, one on a server that pushes its metrics from outside the cluster, and the public demo |
| **1 page to keep open** | the first thing Grafana shows: is anything wrong now and what, how many incidents there were and how long they took, how available the midPoints were, what the automation ran and what waits for an approval, whether the backups would bring them back |
| **9 dashboards, 35 alert rules** | from "is it up" to "which reconciliation is late", "how fast does the disk fill" and "how old is the newest backup" |
| **1 place for the logs** | of midPoint, its database, its proxy and the system journal, under the same names as the metrics. A line written on a server outside the cluster can be read in Grafana 12 seconds later |
| **0 changes to midPoint** | the exporter reads the REST API and the actuator: no agent, no extra jar, no restart |
| **405 REST requests** | a Postman collection of every operation the REST controllers of 4.11 define |
| **Under 10 minutes** | from a full disk to a clean one: alert, plan, approval by a person, clean-up, check. midPoint kept running |
| **A restore every week** | the server restores its own newest backup aside and checks that the keystore still opens what the database holds |
| **5 minutes at most** | of work lost if the server disappears: the database ships its log to a bucket in another location. Measured at the restore tests: under a minute |
| **2 minutes** | from a freshly installed second server to midPoint answering on the restored data, its secrets readable. The upgrade to the next release was then rehearsed on that copy, not on the real server |

## The whole picture

```mermaid
flowchart TB
  subgraph fleet["midPoint, wherever it runs"]
    k8s["in Kubernetes<br/>Helm chart, Argo CD"]
    vm["on a server<br/>Ansible"]
    ext["somewhere else<br/>behind a firewall"]
  end
  exp["midpoint-exporter<br/>reads the REST API and the actuator"]
  prom[("Prometheus")]
  logs["Alloy<br/>reads the logs"]
  loki[("Loki")]
  graf["Grafana<br/>9 dashboards"]
  am["Alertmanager<br/>35 alert rules"]
  person(["on-call person"])
  asc["Ascender<br/>plan, approval, run"]
  bak[("Backups<br/>elsewhere,<br/>restore test<br/>every week")]

  k8s --> exp
  vm --> exp
  ext --> exp
  exp -- "scraped or pushed" --> prom
  k8s --> logs
  vm --> logs
  logs -- "pushed" --> loki
  prom --> graf
  loki --> graf
  prom --> am
  am -- "e-mail, SMS" --> person
  am -- "disk alert" --> asc
  person -- "approves the plan" --> asc
  asc -. "what ran,<br/>what waits" .-> prom
  asc -. "Ansible over SSH" .-> vm
  vm -- "nightly, log<br/>every 5 minutes" --> bak

  classDef cMp fill:#2563eb,stroke:#1e40af,color:#ffffff
  classDef cObs fill:#059669,stroke:#047857,color:#ffffff
  classDef cResp fill:#d97706,stroke:#b45309,color:#ffffff
  classDef cHuman fill:#7c3aed,stroke:#6d28d9,color:#ffffff
  classDef cStore fill:#475569,stroke:#334155,color:#ffffff
  class k8s,vm,ext cMp
  class exp,prom,graf,logs,loki cObs
  class am,asc cResp
  class person cHuman
  class bak cStore
```

Blue is midPoint, green is what watches it, orange is what reacts, purple is a person, grey is
where things are kept. The same colours are used in the diagrams below.

## The parts

| Repository | What it is | State |
|---|---|---|
| [midpoint-helm](https://github.com/lukas-pastva/midpoint-helm) | Helm chart: midPoint in a StatefulSet, PostgreSQL bundled or external, passwords generated in the cluster, probes, restricted security context | chart 0.1.0, runs under Argo CD |
| [midpoint-ansible](https://github.com/lukas-pastva/midpoint-ansible) | For a midPoint on a plain server, with Ansible. Operations: the runbooks as playbooks, for a disk that is filling up, for the backups, for a restore onto another server and for an upgrade of midPoint. Onboarding: one playbook that puts monitoring, a collector that sends the logs to Loki and backups with a weekly restore test on a midPoint that already runs. The playbook that installs PostgreSQL and midPoint on an empty server is kept on a page of its own | one server installed from nothing, playbooks and backups rehearsed on it; the restore and the upgrade rehearsed on a second one; the onboarding playbook run against the first, where it had nothing left to add |
| [midpoint-exporter](https://github.com/lukas-pastva/midpoint-exporter) | Prometheus exporter in Go: probes, JVM and Tomcat, nodes, resources, tasks, counts of objects, open approvals. Scraped, or pushing by remote write from a network Prometheus cannot reach | v0.2.1, binaries, image, chart |
| [midpoint-grafana-dashboards](https://github.com/lukas-pastva/midpoint-grafana-dashboards) | Nine dashboards (a home page and a comparison for the whole fleet, seven for one midPoint, one of them on its logs in Loki) and 35 alert rules with unit tests, generated from one script; a small exporter for what the automation ran | v0.8.3 |
| [midpoint-postman](https://github.com/lukas-pastva/midpoint-postman) | Postman collection of the whole REST API of midPoint 4.11, safe to run as a whole | 405 requests, run against 4.11.2 |

Around them, used as they come: [Argo CD](https://argo-cd.readthedocs.io/),
[kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack),
[Ascender](https://github.com/ctrliq/ascender) (runs Ansible playbooks as jobs, with approvals
and an API), Argo Events for the alert hook, OpenLDAP, for the logs
[Loki](https://grafana.com/oss/loki/) and [Grafana Alloy](https://grafana.com/docs/alloy/latest/),
and for the backups
[pgBackRest](https://pgbackrest.org/) and [restic](https://restic.net/).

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
    mon["exporter, node_exporter,<br/>Prometheus agent, log collector"] --> mp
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
- **A server.** Any machine with a second disk, and one command for everything on it. Logs and
  database sit on separate file systems, so a log that runs wild cannot stop PostgreSQL. The
  firewall in front lets nothing but SSH in; midPoint is reached through a tunnel or through one
  named proxy. Its backups leave the server every night, the log of the database every five
  minutes (see *Backups that prove themselves*).

## Seeing it: one monitoring for many midPoints

```mermaid
flowchart TB
  subgraph near["A network Prometheus can reach"]
    mp1["midPoint"] -- "REST API, actuator" --> e1["exporter"]
    mp1 -- "log of the pod" --> a1["Alloy"]
  end
  subgraph far["A DMZ, a customer's network"]
    mp2["midPoint and its server"] -- "REST API, actuator,<br/>node_exporter" --> e2["exporter and<br/>Prometheus agent"]
    mp2 -- "logs of midPoint, PostgreSQL,<br/>nginx, the journal" --> a2["Alloy"]
  end
  prom[("Prometheus<br/>also a remote-write receiver")]
  loki[("Loki<br/>the logs, for 14 days")]
  graf["Grafana<br/>filter by instance, env, country"]

  e1 -- "pull: Prometheus scrapes it" --> prom
  e2 -- "push: remote write over HTTPS,<br/>connections go out only" --> prom
  a1 --> loki
  a2 -- "push over HTTPS:<br/>same door, same login" --> loki
  prom --> graf
  loki --> graf

  classDef cMp fill:#2563eb,stroke:#1e40af,color:#ffffff
  classDef cObs fill:#059669,stroke:#047857,color:#ffffff
  class mp1,mp2 cMp
  class e1,e2,a1,a2,prom,loki,graf cObs
```

- **Pull and push side by side.** A midPoint that Prometheus cannot reach sends its metrics
  itself. The receiver is one exact path behind HTTP Basic, with a login per midPoint.
- **Told apart by labels only:** `instance` is the name of a midPoint, `env` and `country` group
  the fleet. One dashboard compares all of them, seven go into one.
- **The logs in the same place, under the same names.** A collector (Grafana Alloy) next to each
  midPoint sends its log to Loki: in Kubernetes from the log of the pod, on a server also the
  logs of PostgreSQL and nginx and the system journal. A server outside the cluster pushes them
  through the door its metrics use, with the same login, to one more exact path; nothing can be
  read through it. The records carry the labels of the metrics plus `source` and a `level` that
  is spelled the same whatever the source calls it, and a stack trace is one record, not thirty.
  *midPoint / Logs* opens from any other dashboard on the midPoint you were looking at: errors
  and warnings over time, the classes of midPoint and the units of the server that complain
  most, and the records themselves, filtered by source, level and text. What a disk clean-up
  deletes on the server stays readable here.
- **A graph says that something happened, the log says what.** Every graph about one midPoint
  carries a red mark where its log, or the log of its server, holds an error; pointing at the
  mark shows the record. The home page counts the errors in the log per midPoint and tells when
  the logs of one have gone silent. A click on a midPoint, a task or a resource opens the
  records that are about it. And on the logs, the times when an alert was firing are drawn
  across the charts.
- **One page to keep open.** *midPoint / Home* is what Grafana opens with and what belongs on the
  screen on the wall. Top to bottom: ALL CLEAR, WARNING or CRITICAL; the alerts that fire, with
  the midPoint and the file system, task or resource they are about; one row per midPoint; then,
  over the time range chosen, the incidents (how many, how long together and on average, which
  alerts were behind them), the availability, the restarts; what the automation did (which
  playbooks and workflows ran and how they ended, which approval waits for a person and since
  when); whether the backups would bring the midPoints back and how much a restore would lose;
  the fullest disks; and whether the monitoring itself delivers. An incident is a stretch of time in which a midPoint has a warning or critical
  alert firing, so a disk that passes 80 % and then 90 % is one incident with two alerts. The
  numbers come from the alerts Prometheus already keeps, nothing has to be written down by hand.
  The runs of the automation come from an exporter that reads its API with a read-only token:
  Ascender's own metrics count updates of the project from git and approvals together with
  playbooks, and know no playbook by name.
  Links to the midPoints, the automation and this page sit in its top bar.
- **What the alerts cover:**

  | Group | Examples |
  |---|---|
  | Is it there | down, REST not answering, metrics missing, restarted |
  | Is it doing its work | a node not checking in, the scheduler stopped, a resource down, a task failed or overdue, an approval waiting too long |
  | Is it close to a limit | requests failing or slow, request threads, heap, garbage collection, open files, disk |
  | The server under it | file system 80 % full, 90 % full, full within a day at the current rate |
  | Its backups | the newest one older than 26 hours, none at all, the repository out of reach, the log of the database not shipped, the restore test failed or not passed for 8 days |
  | The monitoring itself | midPoint refuses the exporter's login, a collector fails, pushed samples are dropped |

- **Who is told:** warnings and criticals by e-mail, criticals also by SMS, in working hours
  only and never for the demo environment.

## From an alert to a clean disk

Two things on a midPoint server grow without end: the logs and the audit records. The runbook
for a full disk is three playbooks in
[midpoint-ansible](https://github.com/lukas-pastva/midpoint-ansible#when-a-disk-fills-up): a
report, a clean-up of logs, a clean-up of audit records older than the agreed retention. This is
what happens when the alert fires, as it ran on 29 December 2026 (Monitoring is Prometheus and
Alertmanager; midPoint kept running and was not restarted):

```mermaid
%%{init: {'sequence': {'mirrorActors': false}}}%%
sequenceDiagram
  autonumber
  participant S as Server
  participant M as Monitoring
  participant H as Alert hook
  participant W as Ascender
  actor O as On call

  S->>M: disk 91 % full
  Note over M: alert fires after 5 minutes
  M->>O: SMS, e-mail
  M->>H: webhook
  H->>W: start, this server only
  W->>S: plan (check mode)
  S-->>W: 11 old logs, 2640 MB
  H->>O: e-mail, plan waits
  O->>W: approves
  W->>S: delete, check health
  S-->>W: 3 % full, midPoint up
  M->>O: e-mail, resolved
```

The alert waited its six minutes to be sure; from its firing to a clean disk it took three more.
The workflow is the same whether an alert starts it or a person does:

```mermaid
stateDiagram-v2
  [*] --> Plan: an alert or a person starts it
  Plan --> Waiting: the plan is ready
  Plan --> Stopped: nothing safe to delete, or a guard refuses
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

## Backups that prove themselves

A backup of the database is not yet a backup of midPoint. The passwords and other secrets midPoint
stores are encrypted with a key that lives in a file next to it, the keystore: a database
restored without that file starts, and cannot read them. And a backup nobody has restored is a
hope. So the server in
[midpoint-ansible](https://github.com/lukas-pastva/midpoint-ansible#backups) backs up both,
encrypted, to somewhere that is not the server (an S3 bucket or a mounted share), and every week
restores what it backed up:

```mermaid
flowchart TB
  subgraph srv["midPoint server"]
    direction LR
    pg[("PostgreSQL")]
    home["midPoint home<br/>keystore, config.xml"]
  end
  subgraph repo["Elsewhere, encrypted"]
    direction LR
    r1[("pgBackRest<br/>nightly backups,<br/>write-ahead log")]
    r2[("restic<br/>nightly snapshots")]
  end
  test["Restore test<br/>every week,<br/>on a copy"]
  prom["Prometheus<br/>7 alerts"]

  pg -- "every night,<br/>log every 5 minutes" --> r1
  home -- "every night" --> r2
  r1 -- "newest backup, log" --> test
  r2 -- "keystore" --> test
  test -- "passed or failed,<br/>age of the data" --> prom

  classDef cMp fill:#2563eb,stroke:#1e40af,color:#ffffff
  classDef cObs fill:#059669,stroke:#047857,color:#ffffff
  classDef cResp fill:#d97706,stroke:#b45309,color:#ffffff
  classDef cStore fill:#475569,stroke:#334155,color:#ffffff
  class pg,home cMp
  class prom cObs
  class test cResp
  class r1,r2 cStore
```

- **Any moment of the last two weeks.** With the write-ahead log the database can be brought back
  as it was at a chosen minute, not only as it was last night. The same script gives a copy as of
  that minute next to the running database, for the day somebody deletes the wrong objects.
- **The test asks the questions a restore would.** Does PostgreSQL open the restored copy, how old
  is the newest change in it, is every table and index sound, and does the restored keystore hold
  every key that the restored database names. It ends with two numbers for the ticket: how long
  the database took to come back and how much a restore at that moment would have lost.
- **Measured at the repository.** The alerts look at what the repository lists, not at whether a
  script ran: a backup older than 26 hours, a log that stopped arriving, a restore test that
  failed or has not passed for 8 days.

What a loss would cost, in the two numbers people ask for:

| | By design | Measured on the test server |
|---|---|---|
| Work lost when the server disappears | five minutes at most: a segment of the log is shipped at least that often | 24 and 46 seconds at two restore tests from the bucket |
| Time until the database is back | grows with the database | 8 seconds for 164 MB, fetched from a bucket in another location |

A whole recovery also needs a server to restore onto, and a midPoint that starts on the result.
That was rehearsed too: see the next section.

A report, a backup now and the restore test are also job templates in Ascender. They need no
approval, because they delete nothing, and Ascender holds no secret for them: the keys of the
bucket are on the server only.

Broken on purpose, each of these was caught: 64 bytes overwritten in one file of a backup (the
restore test failed on its checksum), a keystore that does not belong to the database (the test
named the missing key), a repository that could not be reached (the backup failed, the metrics
said so, and PostgreSQL shipped the kept log by itself once it was back), a database kept from
shipping its log for 45 minutes (the alert came by e-mail 37 minutes after the stop, and the next
restore test failed because its newest data was 38 minutes old).

## A second server: the restore, then the upgrade, rehearsed

The weekly test restores on the server itself. After an outage the questions are other ones: the
server is gone, how long until midPoint answers again, and does it still know its secrets. And
before every upgrade: what will it do to *our* data. One rehearsal answers both. A second server
is installed by the same playbook, restored from the bucket alone, and the upgrade is run on that
copy first:

```mermaid
flowchart TB
  prod["midPoint server<br/>4.11.2,<br/>keeps running"]
  bak[("Backups<br/>in a bucket")]
  copy["Second server<br/>reads only,<br/>tasks stopped"]
  up["The same copy<br/>on 4.11.3"]

  prod -- "every night,<br/>log every 5 minutes" --> bak
  bak -- "restore.yml:<br/>2 minutes" --> copy
  copy -- "upgrade.yml:<br/>down 2 minutes" --> up

  classDef cMp fill:#2563eb,stroke:#1e40af,color:#ffffff
  classDef cStore fill:#475569,stroke:#334155,color:#ffffff
  class prod,copy,up cMp
  class bak cStore
```

- **The copy cannot hurt the original.** It only reads the bucket: its backup scripts refuse to
  write, and its database is told twice not to ship a log of its own, because two servers that
  write their history into one repository spoil it for the next restore. midPoint starts there
  with its task scheduler stopped, so no reconciliation of the original runs a second time
  against the same systems.
- **Does it know its secrets?** Asked the direct way: a user of the original logged in on the
  copy with its own password. midPoint stores passwords encrypted, so that login works only with
  the restored keystore.
- **The upgrade follows Evolveum's upgrade guide, with ninja.** The installed release checks
  what is there, the new release brings the database schema up to date and replaces the
  installation, the initial objects are merged, and the same check is made again at the end by
  the new release. The playbook wants the server named, goes only upwards, and a run that
  stops half way can be started again.
- **What a rehearsal is for.** This one found three mistakes before a real server met them:
  the restore gave the installation directory to a user number that does not exist on the new
  server; ninja stopped half way through replacing the installation, at a directory the archive
  had left to root, with the jars already replaced; and the check of the new release refuses
  the old installation, so it has to be asked before by the old ninja and after by the new one.
  All three are fixed in the playbooks.

| | Measured on a second server, the first one running throughout |
|---|---|
| Restore, until midPoint answers | 1 minute 55 seconds; the database itself was open after 16 seconds (164 MB) |
| Work that would have been lost | 4 minutes 31 seconds one time, 53 seconds the other; five minutes at most by design |
| Upgrade 4.11.2 to 4.11.3 on the copy | 3 minutes 24 seconds for the playbook, midPoint down for 2 minutes 3 seconds; no error in its log, the same login still working |
| The original | the same process as before, its repository untouched: no second history, no lock, its log still arriving |

The second server was deleted afterwards. Not rehearsed: the restored server taking the backups
over, a release that changes the database schema, another feature release, and a database of a
real size. The first server itself still runs 4.11.2.

## Identities: midPoint feeds the tools the team uses

```mermaid
flowchart TB
  mp["midPoint<br/>people and roles"] -- "LDAP connector:<br/>accounts, groups, passwords" --> ldap[("OpenLDAP")]
  eng(["engineer"]) -- "signs in" --> dex["Dex in Argo CD"]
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
  argo --> apps["midPoint, exporter, Prometheus, Loki,<br/>dashboards, Ascender, OpenLDAP"]
  vault["password manager"] --> op["operator in the cluster"] --> sec["Secrets"]
  sec --> apps
  ans["Ansible"] --> onvm["midPoint on the server"]
  srv["a server with a second disk,<br/>a firewall in front"] --> onvm
  vault -. "backup keys,<br/>for one run" .-> ans

  classDef cMp fill:#2563eb,stroke:#1e40af,color:#ffffff
  classDef cStore fill:#475569,stroke:#334155,color:#ffffff
  class apps,onvm cMp
  class git,vault,sec cStore
```

- **Everything is in Git,** the cluster side as charts and values under Argo CD, the server side
  as Ansible playbooks. The server itself is taken as given: the playbooks ask for a machine with
  a second disk and a firewall in front, wherever it comes from. The cluster's own repository is
  private; what matters from it is on this page.
- **No password is in Git.** Secrets come from a password manager through an operator, or are
  generated in place and never rendered into a manifest. The keys of the backup bucket and the
  two passphrases the backups are encrypted with go from the password manager into the
  environment of one playbook run, and from there to files on the server that only root and the
  database's own user can read. The passphrases stay in the password manager as well: they are
  what makes the bucket readable once the server is gone.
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
| Server | installed on an empty machine in under five minutes, survives a reboot, a second run changes nothing |
| Exporter | pull and push, three midPoints in one Prometheus, every collector |
| Dashboards and alerts | every query against real data, rules unit-tested, disk alerts fired for real and were delivered |
| Logs | of two midPoints in one Loki, one read from its pod, one pushed from its server: a line written on the server was in Grafana 12 seconds later, a stack trace of 33 lines is one record, the door for pushing lets nothing be read, the collector on the server runs as its own user with the one capability it needs to read the logs. On the dashboards of metrics the marks of the errors stand at the spikes of CPU and disk of the server; a click on a task opened the 14 records that name it |
| Postman collection | 325 requests sent in one run, none failed |
| Disk playbooks | logs and audit clean-up rehearsed with made-up data, every guard tried |
| Alert to approval to clean-up | the run in the diagram above |
| Automation on the home page | a workflow left waiting showed as one approval with its age, its denial as one failed run; a run made while the exporter was stopped was counted when it came back |
| Backups | in an S3 bucket in another location than the server: a restore test from the bucket passes in 15 seconds on a small database. A damaged backup, a wrong keystore and a missing repository each caught; a log kept from shipping raised its alert; a copy as of a chosen moment |
| Restore and upgrade | on a second server, from the bucket alone: midPoint answering in two minutes with its secrets readable, then 4.11.2 to 4.11.3 on that copy; the original untouched |
| LDAP | a role in midPoint created the account, the group membership and the password in OpenLDAP; signing in to Argo CD with that account works |

Not there yet, or not proven: a restored server taking the backups over, the upgrade of the
real server and one across feature releases, backups of the midPoint in Kubernetes, a bucket
that even a compromised server cannot empty, more than one node of midPoint, an alert when the
logs of a midPoint stop arriving or fill with errors, the audit clean-up started by an alert,
and an approval that runs out of its hour.

## Licence

[MIT](LICENSE)
