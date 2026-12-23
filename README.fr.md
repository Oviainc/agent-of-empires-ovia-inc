![Ovia Inc — la démo d'Agent of Empires, des sessions d'agents de codage en parallèle dans le tableau de bord terminal, tirée du dépôt en amont](docs/assets/demo.gif)

# Ovia Inc — Fork Agent of Empires

**Note de fork.** Ce dépôt est un fork de [agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires), conservé dans la collection Ovia Inc pour le volet des opérations d'agents. Le crédit en amont revient au projet Agent of Empires et à ses contributeurs. Licence : MIT License, préservée depuis le dépôt en amont ; le fichier LICENSE en amont porte le texte MIT complet, copyright (c) 2026 Nathan Brake. Un fichier, src/tui/hyperlink.rs, contient du code dérivé de herdr sous Apache License 2.0, comme le consigne le THIRD_PARTY_NOTICES.md en amont.

OVIA est un studio et un laboratoire qui conçoit, construit et exploite des technologies pour tous, dans tous les domaines : des systèmes qui répondent, apprennent, créent, immergent, sécurisent et durent, le tout géré de bout en bout.

## Ce que c'est

Agent of Empires (AoE) est un gestionnaire de sessions pour agents de codage IA sous Linux et macOS, écrit en Rust. Il fait tourner plusieurs agents de codage en parallèle, chacun dans sa propre session tmux persistante, avec une détection d'état qui montre quel agent est en cours, en attente d'une entrée, inactif ou en erreur. Chaque session peut travailler sur sa propre branche Git grâce à un worktree qu'AoE met en place, et peut tourner dans un bac à sable en conteneur (Docker, Podman ou Apple Containers) quand l'isolement est voulu. Les mêmes sessions se pilotent de trois façons : le tableau de bord terminal lancé par `aoe`, la ligne de commande, et le tableau de bord web démarré par `aoe serve`, qui sert aussi une vue téléphone. L'installation passe par `brew install aoe` (avec tmux installé à côté, comme le décrivait le texte évalué par Ja) ou par le script d'installation en amont ; Windows ne passe que par WSL2, parce qu'AoE dépend de tmux et de la gestion de processus POSIX. Les agents pilotés, tels que le README en amont les énumère, comprennent Claude Code, OpenCode, Mistral Vibe, Codex CLI, Gemini CLI, Antigravity CLI, Cursor CLI, Copilot CLI, Pi.dev, Factory Droid, Hermes, Kiro CLI et Qwen Code ; la commande `aoe agents` affiche la liste et ce qui est installé sur une machine donnée. Au moment du fork, le dépôt en amont est une base de code complète et en développement actif : 4 375 commits, 144 versions publiées, dernière version v1.30.0 du 18 décembre 2026, et des commits la semaine même du fork.

## Histoire

Le motif que ce fork consigne est celui de la salle de contrôle des agents en parallèle : des sessions d'agents nombreuses cessent d'être un travail de suivi à temps partiel quand un seul tableau de bord tient chaque session, son état, sa branche et son diff. Cette forme est au centre de la manière dont le travail OVIA tourne : par agents, productisé, avec des sessions qui survivent à un terminal et un travail qui reste révisable. Nous avons forké Agent of Empires le 23 décembre 2026, sur l'ordre de fork de Ja venu du clavardage Email Scan, au lendemain de la circulation d'un texte évaluant l'outil. Le fork ne revendique rien au-delà de la conservation et d'une base fonctionnelle : la conception, le code et le rythme de publication sont ceux du projet en amont, et la liste des agents pris en charge ci-dessus est un relevé factuel de ce que l'outil pilote, pas une approbation OVIA de tel ou tel agent.

## Ce que nous en gardons

- Une base exécutable pour le volet des opérations d'agents : un tableau de bord unique sur des sessions d'agents de codage en parallèle, avec isolation par worktree et bac à sable en conteneur optionnel.
- Le modèle d'états : en cours, en attente, inactif et en erreur, lisibles d'un coup d'œil sur toutes les sessions, depuis le terminal ou un navigateur.
- Un amont rapide qui mérite un suivi rapproché : constructions nocturnes, publications fréquentes et feuille de route publique, donc un fork révisé face à l'amont dans la rotation régulière plutôt qu'à la dérive.
- La surface de plugins : l'amont livre une API de plugins et des dépôts de plugins, la couture où des extensions côté OVIA s'accrocheraient si un chantier de construction est ordonné.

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
