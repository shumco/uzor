# Working on Uzor

Uzor is an independent Linux-first desktop client for herdr-core. Use English
for code, documentation and the default interface. Keep technical names
conventional. SHUM's visual identity can draw on Russian geometric embroidery,
Gzhel, Khokhloma and the avant-garde.

## Architecture

- Start with Blood UI and bterm. Follow docs/prototype.md before expanding
  the desktop. Record the tested compiler revision and commands once verified.
- Keep reusable components, the SDK and the core protocol client in packages/.
  Compose the desktop in apps/desktop/. Put standalone usage examples in examples/.
- Build first-party features through the public SDK. Allow callers to replace
  the root, supply custom navigation and draw directly with Blood UI.
- Take inspiration from Decompose. Separate component logic from presentation.
  Give children stable identities and scoped lifecycles. Distinguish retained
  runtime state from serializable state. Test logic without opening a window.
- Keep session lifetime independent of view lifetime. Closing a pane should
  detach unless the user explicitly requests process termination.

## Development

- Use isolated test sessions. Never stop or restart a user's core or send
  automated input to a real desktop.
- Add regression tests for state restoration, focus and transport changes.
  Report which checks actually ran and any untested platform behavior.
- Follow LICENSE by directory. Keep SDK packages independent of desktop code.
  Preserve third-party notices and document the origin of imported code.
- Explain non-obvious decisions in comments. Leave change history to Git.
