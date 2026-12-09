# Triage Labels

The skills speak in terms of five canonical triage roles. This file maps those roles to the actual label strings used in this repo's issue tracker.

| Label in mattpocock/skills | Label in our tracker | Meaning                                  |
| -------------------------- | -------------------- | ---------------------------------------- |
| `needs-triage`             | `needs-triage`       | Maintainer needs to evaluate this issue  |
| `needs-info`               | `needs-info`         | Waiting on reporter for more information |
| `ready-for-agent`          | `ready-for-agent`    | Fully specified, ready for an AFK agent  |
| `ready-for-human`          | `ready-for-human`    | Requires human implementation            |
| `wontfix`                  | `wontfix`            | Will not be actioned                     |

When a skill mentions a role (e.g. "apply the AFK-ready triage label"), use the corresponding label string from this table.

Edit the "Label in our tracker" column to match whatever vocabulary you actually use.

## Category labels

The `/triage` skill also expects two category roles, which GitHub already provides by default in this repository:

| Role          | Label in our tracker | Meaning                             |
| ------------- | -------------------- | ----------------------------------- |
| `bug`          | `bug`                | Something is broken                 |
| `enhancement`  | `enhancement`        | New feature or improvement          |

## Wayfinding labels

`/wayfinder` tags the exploration map and its child tickets:

| Label              | Meaning                                            |
| ------------------ | -------------------------------------------------- |
| `wayfinder:map`    | The exploration map issue                           |
| `wayfinder:research`   | A child ticket that researches a question        |
| `wayfinder:prototype`  | A child ticket that prototypes an approach       |
| `wayfinder:grilling`  | A child ticket that grills a decision            |
| `wayfinder:task`      | A child ticket that carries out a task            |

## Provisioning status

All twelve labels above exist in the tracker repository `hiipolf/TrafficMonitor-WDBattery-Monitor-Plugin` (this workspace's `origin`, where the current account has admin rights) and in the doc fork `hiipolf/TrafficMonitorPlugins`. `wontfix`, `bug` and `enhancement` are GitHub's default labels; the remaining nine were created by the setup run with the colours recorded in `docs/agents/label-colors.yaml`.

Upstream `zhongyang219/TrafficMonitorPlugins` carries only the GitHub defaults, and this account holds pull rights there — do not try to create or apply the skill labels against upstream.
