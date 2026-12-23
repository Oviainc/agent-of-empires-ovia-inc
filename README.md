![Ovia Inc — the Agent of Empires demo, coding agent sessions running in parallel in the terminal dashboard, from the upstream repository](docs/assets/demo.gif)

# Ovia Inc — Agent of Empires fork

**Fork note.** This repository is a fork of [agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires), held in the Ovia Inc collection for the agent operations lane. Upstream credit stays with the Agent of Empires project and its contributors. Licence: MIT License, preserved from upstream; the upstream LICENSE file carries the full MIT text, copyright (c) 2026 Nathan Brake. One file, src/tui/hyperlink.rs, contains code derived from herdr under the Apache License 2.0, as recorded in the upstream THIRD_PARTY_NOTICES.md.

OVIA is a studio and a lab that designs, builds and runs technology for anyone, in any domain: systems that answer, learn, create, immerse, secure and last, all of it managed end to end.

## What this is

Agent of Empires (AoE) is a session manager for AI coding agents on Linux and macOS, written in Rust. It runs several coding agent CLIs in parallel, each in its own persistent tmux session, with status detection that shows which agent is running, waiting for input, idle or in error. Each session can sit on its own Git branch through a worktree AoE sets up, and can run inside a container sandbox (Docker, Podman or Apple Containers) when isolation is wanted. The same sessions are steered three ways: the terminal dashboard launched with `aoe`, the command line, and the web dashboard started with `aoe serve`, which also serves a phone view. Install is `brew install aoe` (installing tmux alongside it, as the piece Ja assessed described) or the upstream install script; Windows use runs through WSL2 only, because AoE depends on tmux and POSIX process handling. The agents it drives, as the upstream README lists them, include Claude Code, OpenCode, Mistral Vibe, Codex CLI, Gemini CLI, Antigravity CLI, Cursor CLI, Copilot CLI, Pi.dev, Factory Droid, Hermes, Kiro CLI and Qwen Code; running `aoe agents` shows the list and what is installed on a given machine. At fork time the upstream repository is a complete, actively developed codebase: 4,375 commits, 144 releases, latest release v1.30.0 of Dec 18, 2026, and commits landing the same week as the fork.

## Story

The pattern this fork records is the parallel-agent control room: many agent sessions running at once stop being a part-time tracking job when one dashboard holds every session, its status, its branch and its diff. That shape sits at the centre of how OVIA work runs: agent-run, productized, with sessions that outlive a terminal and work that stays reviewable. We forked Agent of Empires on Dec 23, 2026, on Ja's fork order from the Email Scan chat, the day after a piece assessing the tool circulated. The fork claims nothing beyond curation and a working base: the design, the code and the release pace are the upstream project's, and the supported agent list above is a factual record of what the tool drives, not an OVIA endorsement of any one agent.

## What we hold it for

- A runnable base for the agent operations lane: one dashboard over parallel coding agent sessions, with worktree isolation per session and optional container sandboxing.
- The status model: running, waiting, idle and error read at a glance across every session, from the terminal or a browser.
- A fast-moving upstream worth tracking closely: nightly builds, frequent releases and a public roadmap, so the fork gets reviewed against upstream on the regular rotation rather than drifting.
- The plugin surface: upstream ships a plugin API and plugin repositories, the seam where OVIA-side extensions would attach if a build pass is ordered.

## Version française — section Ovia

**Note de fork.** Ce dépôt est un fork de [agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires), conservé dans la collection Ovia Inc pour le volet des opérations d'agents. Le crédit en amont revient au projet Agent of Empires et à ses contributeurs. Licence : MIT License, préservée depuis le dépôt en amont ; le fichier LICENSE en amont porte le texte MIT complet, copyright (c) 2026 Nathan Brake. Un fichier, src/tui/hyperlink.rs, contient du code dérivé de herdr sous Apache License 2.0, comme le consigne le THIRD_PARTY_NOTICES.md en amont.

OVIA est un studio et un laboratoire qui conçoit, construit et exploite des technologies pour tous, dans tous les domaines : des systèmes qui répondent, apprennent, créent, immergent, sécurisent et durent, le tout géré de bout en bout.

**Ce que c'est.** Agent of Empires (AoE) est un gestionnaire de sessions pour agents de codage IA sous Linux et macOS, écrit en Rust. Chaque agent tourne dans sa propre session tmux persistante, avec détection d'état (en cours, en attente, inactif, en erreur), un worktree Git par session et un bac à sable en conteneur optionnel. Le pilotage se fait depuis le tableau de bord terminal lancé par `aoe`, la ligne de commande, ou le tableau de bord web démarré par `aoe serve`. L'installation passe par `brew install aoe`, tmux étant requis ; Windows ne passe que par WSL2. Au moment du fork, le dépôt en amont est une base de code complète et active : 4 375 commits, 144 versions publiées, dernière version v1.30.0 du 18 décembre 2026.

## Versión en español — sección Ovia

**Nota de fork.** Este repositorio es un fork de [agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires), conservado en la colección Ovia Inc para el carril de operaciones de agentes. El crédito en origen corresponde al proyecto Agent of Empires y a sus contribuyentes. Licencia: MIT License, preservada desde el repositorio en origen; el archivo LICENSE en origen lleva el texto MIT completo, copyright (c) 2026 Nathan Brake. Un archivo, src/tui/hyperlink.rs, contiene código derivado de herdr bajo Apache License 2.0, como consta en el THIRD_PARTY_NOTICES.md en origen.

OVIA es un estudio y un laboratorio que diseña, construye y opera tecnología para cualquier persona, en cualquier dominio: sistemas que responden, aprenden, crean, sumergen, aseguran y duran, todo gestionado de principio a fin.

**Qué es.** Agent of Empires (AoE) es un gestor de sesiones para agentes de codificación con IA en Linux y macOS, escrito en Rust. Cada agente corre en su propia sesión tmux persistente, con detección de estado (en ejecución, en espera, inactivo, en error), un worktree de Git por sesión y un entorno aislado en contenedor opcional. El control se ejerce desde el panel de terminal lanzado con `aoe`, la línea de comandos, o el panel web iniciado con `aoe serve`. La instalación pasa por `brew install aoe`, con tmux como requisito; Windows solo funciona mediante WSL2. En el momento del fork, el repositorio en origen es una base de código completa y activa: 4.375 commits, 144 versiones publicadas, última versión v1.30.0 del 18 de diciembre de 2026.

<p align="center">
  <img src="assets/logo.png" alt="Agent of Empires" width="128">
  <h1 align="center">Agent of Empires (AoE)</h1>
  <p align="center">
    <a href="https://trendshift.io/repositories/22434" target="_blank"><img src="https://trendshift.io/api/badge/repositories/22434" alt="agent-of-empires%2Fagent-of-empires | Trendshift" style="width: 250px; height: 55px;" width="250" height="55"/></a>
  </p>
  <p align="center">
    <a href="https://github.com/agent-of-empires/agent-of-empires/actions/workflows/ci.yml"><img src="https://github.com/agent-of-empires/agent-of-empires/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
    <a href="https://runs-on.com"><img src="https://img.shields.io/badge/CI%20runners-RunsOn-2ea44f" alt="CI runners: RunsOn"></a>
    <a href="https://formulae.brew.sh/formula/aoe"><img src="https://img.shields.io/homebrew/v/aoe" alt="Homebrew"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"></a>
    <a href="https://clawhub.ai/njbrake/aoe"><img src="https://img.shields.io/badge/ClawHub-aoe-blue" alt="ClawHub"></a>
    <br>
    <a href="https://www.youtube.com/@agent-of-empires"><img src="https://img.shields.io/badge/YouTube-channel-red?logo=youtube" alt="YouTube"></a>
    <a href="https://x.com/agentofempires"><img src="https://img.shields.io/badge/follow-%40agentofempires-black?logo=x&logoColor=white" alt="Follow @agentofempires"></a>
    <a href="https://discord.gg/5N3QKX3f6s"><img src="https://img.shields.io/badge/Discord-Mozilla.ai-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  </p>
</p>

**An AI coding agent orchestrator with the building blocks for your own
software factory.** aoe runs and coordinates agents on your machine, each in a
persistent session, optionally on its own branch and in a container. Assemble the
pieces once, steer from the terminal or a browser, and the agents keep building
while you are away.

The factory is yours. It runs locally, drives the agent CLIs you already use,
and needs no account or hosted service: no platform can reprice it or lock you
in.

## Install

Requires [tmux](https://github.com/tmux/tmux/wiki) on Linux or macOS.
[Docker](https://www.docker.com/) is optional, for sandboxing.

```bash
curl -fsSL https://raw.githubusercontent.com/agent-of-empires/agent-of-empires/main/scripts/install.sh | bash
```

Or with Homebrew:

```bash
brew install aoe
```

Then run `aoe` for the terminal UI, or `aoe serve` for the web UI. Nix, source
builds and the nightly channel are covered in
[Installation](https://www.agent-of-empires.com/docs/installation/).

<p align="center">
  <img src="docs/assets/demo.gif" alt="Agent of Empires Demo" width="800">
  <br>
  <a href="https://www.youtube.com/watch?v=Kk8dX_F-P4E">Watch the getting started video</a>
</p>

<p align="center"><sub>The same agents, from any browser:</sub></p>

<table align="center">
  <tr>
    <td align="center" valign="middle">
      <img src="docs/assets/web-desktop.gif" alt="Web dashboard on a laptop" width="560">
      <br><sub><b>Desktop</b>: full dashboard, terminal, and diffs</sub>
    </td>
    <td align="center" valign="middle">
      <img src="docs/assets/web-mobile.gif" alt="Web dashboard on a phone" width="200">
      <br><sub><b>Phone</b>: Claude Code in the terminal view</sub>
    </td>
  </tr>
</table>

## Documentation

- [Quick start](https://www.agent-of-empires.com/docs/quick-start/) and
  [guides](https://www.agent-of-empires.com/guides/)
- [CLI](https://www.agent-of-empires.com/docs/cli/reference/) and
  [HTTP API](https://www.agent-of-empires.com/docs/api/) references
- [Roadmap](https://github.com/orgs/agent-of-empires/projects/1)

## FAQ

**What happens when I close aoe?** Nothing. Sessions keep running in the
background until you delete them. `Ctrl+b d` detaches from a terminal session;
`Ctrl+Q` leaves the structured view.

**Which agents are supported?** Run `aoe agents` for the list and what is
installed on your machine.

**Does it work on Windows?** Only through WSL2. AoE depends on tmux and POSIX
process handling.

**Is it just tmux?** Terminal sessions are plain tmux sessions you can
`tmux attach` to. AoE adds status detection, worktrees, sandboxes, the
dashboard and diff review around them.

## Contributing

Start with [CONTRIBUTING.md](CONTRIBUTING.md). Area owners and merge rules are
in [MAINTAINERS.md](MAINTAINERS.md); local builds are in
[docs/development.md](docs/development.md). AoE is inspired by
[agent-deck](https://github.com/asheshgoplani/agent-deck). Office hours run
Tuesdays at 9:00am ET on Discord:
[RSVP to the next one](https://discord.com/events/1089876418936180786/1541803604036419725).

## Special thanks

<p align="center">
  <a href="https://aws.amazon.com/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/thanks/aws-white.svg"><img src="assets/thanks/aws.svg" alt="AWS" height="32"></picture></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://tessl.io/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/thanks/tessl-white.svg"><img src="assets/thanks/tessl.svg" alt="Tessl" height="32"></picture></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://runs-on.com/"><img src="https://runs-on.com/runs-on.png" alt="RunsOn" height="40"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://www.mozilla.ai/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/thanks/mozilla-ai-white.svg"><img src="assets/thanks/mozilla-ai.svg" alt="Mozilla.ai" height="22"></picture></a>
</p>

[AWS](https://aws.amazon.com/) and [Tessl](https://tessl.io/) for usage
credits, [RunsOn](https://runs-on.com/) for the CI runners, and
[Mozilla.ai](https://www.mozilla.ai/) for hosting our Discord community.

## License

MIT License. See [LICENSE](LICENSE) for details.

One file, `src/tui/hyperlink.rs`, contains code derived from
[herdr](https://github.com/herdrdev/herdr) under the Apache License 2.0. See
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and
[licenses/Apache-2.0.txt](licenses/Apache-2.0.txt).
