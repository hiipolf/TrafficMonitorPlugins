# AGENTS.md

Guidance for coding agents working in this repository.

## Project

This repository (`zhongyang219/TrafficMonitorPlugins`) hosts the **download pages and documentation** for [TrafficMonitor](https://github.com/zhongyang219/TrafficMonitor) plugins. It is not a plugin's source tree: plugin code lives in its own repository and this repo links to it.

## Agent skills

### Issue tracker

Issues and specs live in the tracker repo's GitHub Issues (`hiipolf/TrafficMonitor-WDBattery-Monitor-Plugin` — this workspace's `origin`, the user's own GPL-3.0 plugin repo). The download-page/doc fork `hiipolf/TrafficMonitorPlugins` only receives the plugin's download-page entry. See `docs/agents/issue-tracker.md`.

### Triage labels

The default five triage roles plus the two category labels and the five `wayfinder:*` labels. See `docs/agents/triage-labels.md`.

### Domain docs

single-context — one root `GLOSSARY.md`, architecture decisions in `docs/adr/`. See `docs/agents/domain.md`.

Canonical vocabulary lives in `GLOSSARY.md` — **slot**, **slot binding**, **snapshot**, **freshness**, **tooltip**, **poll context**, plus **presentation core** and **plugin shell**. The three load-bearing decisions are recorded in `docs/adr/`: 0001 the host reads snapshots, never devices; 0002 eight fixed user-bound slots; 0003 the GPL fork ships the plugin.
