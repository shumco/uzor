# First interactive terminal

The first decision is whether Blood UI can support a responsive terminal
and a customizable desktop on Linux. Test the two separately so we can
distinguish toolkit limitations from transport problems.

## 1. Establish a baseline

Record the Blood revision, toolchain version, display backend and GPU.
Build [bterm](https://github.com/anomalyco/blood/tree/dev/apps/bterm) and run
its demo and an interactive shell in isolation. Check Cyrillic and Latin
input, keyboard shortcuts, selection, clipboard, scrolling, fractional
scaling and fast resizing. Record any differences between Wayland and X11.

## 2. Attach to an isolated core

Use a private core session and a disposable shell. Follow the
[core protocol](https://github.com/herdrdev/herdr-core/blob/HEAD/schema/README.md)
for the installed version. Use one framed connection through `hc connect`.

- List terminals, subscribe to changes and attach to the test shell.
- Feed terminal output to [Blood's terminal widget](https://github.com/anomalyco/blood/tree/dev/pkg/ui/terminal).
  Keep framing, flow control and reconnect logic separate from rendering.
- Route user input and automatic terminal replies through the appropriate
  channels. Respect resize leadership when a second client attaches.
- Disconnect and reconnect. Verify the shell PID and a shell variable
  survive. Distinguish a lost connection from a process exit.

## 3. Exercise the public API

Build two presentations of one session list, a sidebar and a command
palette. Switch between them while a shell produces output. Check that
the selected session survives, focus returns to the terminal on dismissal,
and repeated switches create no duplicate subscriptions.

Hide, restore and dispose of a terminal component. Verify that disposal
releases local resources and leaves the remote process running. Test
explicit termination separately.

Record failures and minimal reproductions before deciding which parts of
the toolkit to extend.
