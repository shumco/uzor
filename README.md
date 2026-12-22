# Uzor · Узор

A programmable desktop workspace for developers and AI agents, by [SHUM](https://github.com/shumco).

Uzor is in early development. There is no runnable desktop build yet.

## The idea

Start with a terminal and a list of running agents. Put the list in a sidebar,
turn it into a grid of live sessions, or open it in a separate window.
Changing the layout should preserve each session and its state.

The goal is to build the entire desktop with the same public API available
to anyone customizing it. You should be able to replace the root component,
write a navigation model, or draw a custom control without patching the app.

## First milestone

Connect one [Blood](https://github.com/anomalyco/blood) terminal pane to
[herdr-core](https://github.com/herdrdev/herdr-core) on Linux. Type into a
running shell, resize the pane, close the window and reattach to the same
session. See the [prototype plan](docs/prototype.md) for the test cases.

## Licensing

| Area | License |
| --- | --- |
| [Desktop app](apps/desktop/) | [MPL-2.0](apps/desktop/LICENSE) |
| [Framework and SDK](packages/), examples, documentation and tooling | [Apache-2.0](packages/LICENSE) |

See [LICENSE](LICENSE) for scope, brand artwork and third-party material.
