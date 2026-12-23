![Ovia Inc — la demostración de Agent of Empires, sesiones de agentes de codificación en paralelo en el panel de terminal, tomada del repositorio en origen](docs/assets/demo.gif)

# Ovia Inc — Fork Agent of Empires

**Nota de fork.** Este repositorio es un fork de [agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires), conservado en la colección Ovia Inc para el carril de operaciones de agentes. El crédito en origen corresponde al proyecto Agent of Empires y a sus contribuyentes. Licencia: MIT License, preservada desde el repositorio en origen; el archivo LICENSE en origen lleva el texto MIT completo, copyright (c) 2026 Nathan Brake. Un archivo, src/tui/hyperlink.rs, contiene código derivado de herdr bajo Apache License 2.0, como consta en el THIRD_PARTY_NOTICES.md en origen.

OVIA es un estudio y un laboratorio que diseña, construye y opera tecnología para cualquier persona, en cualquier dominio: sistemas que responden, aprenden, crean, sumergen, aseguran y duran, todo gestionado de principio a fin.

## Qué es

Agent of Empires (AoE) es un gestor de sesiones para agentes de codificación con IA en Linux y macOS, escrito en Rust. Ejecuta varios agentes de codificación en paralelo, cada uno en su propia sesión tmux persistente, con detección de estado que muestra qué agente está en ejecución, en espera de una entrada, inactivo o en error. Cada sesión puede trabajar en su propia rama de Git mediante un worktree que AoE prepara, y puede correr dentro de un entorno aislado en contenedor (Docker, Podman o Apple Containers) cuando se busca aislamiento. Las mismas sesiones se controlan de tres maneras: el panel de terminal lanzado con `aoe`, la línea de comandos, y el panel web iniciado con `aoe serve`, que también ofrece una vista para teléfono. La instalación pasa por `brew install aoe` (con tmux instalado junto a ella, como describía el texto evaluado por Ja) o por el script de instalación en origen; Windows solo funciona mediante WSL2, porque AoE depende de tmux y del manejo de procesos POSIX. Los agentes que controla, tal como el README en origen los enumera, incluyen Claude Code, OpenCode, Mistral Vibe, Codex CLI, Gemini CLI, Antigravity CLI, Cursor CLI, Copilot CLI, Pi.dev, Factory Droid, Hermes, Kiro CLI y Qwen Code; el comando `aoe agents` muestra la lista y lo que está instalado en una máquina dada. En el momento del fork, el repositorio en origen es una base de código completa y en desarrollo activo: 4.375 commits, 144 versiones publicadas, última versión v1.30.0 del 18 de diciembre de 2026, y commits en la misma semana del fork.

## Historia

El patrón que este fork registra es el de la sala de control de agentes en paralelo: muchas sesiones de agentes a la vez dejan de ser un trabajo de seguimiento a tiempo parcial cuando un solo panel reúne cada sesión, su estado, su rama y su diff. Esa forma está en el centro de cómo opera el trabajo de OVIA: ejecutado por agentes, productizado, con sesiones que sobreviven a un terminal y un trabajo que sigue siendo revisable. Forkeamos Agent of Empires el 23 de diciembre de 2026, por la orden de fork de Ja desde el chat Email Scan, al día siguiente de que circulara un texto que evaluaba la herramienta. El fork no reivindica nada más allá de la curaduría y una base funcional: el diseño, el código y el ritmo de publicación son del proyecto en origen, y la lista de agentes compatibles de arriba es un registro factual de lo que la herramienta controla, no una aprobación de OVIA a ningún agente en concreto.

## Para qué lo guardamos

- Una base ejecutable para el carril de operaciones de agentes: un panel único sobre sesiones paralelas de agentes de codificación, con aislamiento por worktree y entorno en contenedor opcional.
- El modelo de estados: en ejecución, en espera, inactivo y en error, legibles de un vistazo en todas las sesiones, desde el terminal o un navegador.
- Un origen rápido que merece un seguimiento cercano: compilaciones nocturnas, publicaciones frecuentes y una hoja de ruta pública, de modo que el fork se revise frente al origen en la rotación regular en lugar de derivar.
- La superficie de plugins: el origen entrega una API de plugins y repositorios de plugins, la costura donde se acoplarían extensiones del lado de OVIA si se ordena una fase de construcción.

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
