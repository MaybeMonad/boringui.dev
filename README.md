# BoringUI

**Boring until you touch it.** BoringUI is an open-source collection of React components installed as source through the shadcn CLI. The work is in the moment a control responds: hover previews where your click will land, a pressed surface contracts without moving its label, and springs let motion change direction instead of restarting from zero.

[Live site](https://boringui.dev/) · [Components](https://boringui.dev/components/) · [Installation](https://boringui.dev/docs/) · [Development notes](docs/development-notes.md)

[![BoringUI — Boring until you touch it](https://boringui.dev/metadata/og.png)](https://boringui.dev/brand/)

## Start here

This repository is the public home for BoringUI's project overview and development notes. Current components are installed from the live registry at [boringui.dev](https://boringui.dev/). The early demo implementation that used to live here has been removed in favor of that registry and the notes below.

## Install

In a shadcn project, add this entry inside the `registries` object in `components.json`:

```json
{ "@boringui": "https://boringui.dev/r/{name}.json" }
```

Choose one primitive flavor where both are available:

```bash
npx shadcn@latest add @boringui/base/button  # Base UI
npx shadcn@latest add @boringui/button       # Radix
```

Or install directly without adding the registry:

```bash
npx shadcn@latest add https://boringui.dev/r/button.json
```

## What "boring" means now

Early on, Boring meant minimal, useful, and consistent. The sharper question now is: **once someone touches it, what should change and what should stay put?**

- **Motion as information.** Transitions explain a state change. Nothing moves just to decorate the page.
- **Hover as preview.** A moving highlight shows the next likely target before the click.
- **Springs over fixed durations.** Motion can be interrupted and redirected without a visible restart.
- **Source you own.** Components are installed into your project, so your theme tokens and product rules apply directly.
- **Native semantics stay.** Keyboard focus, disabled states, form behavior, and reduced-motion preferences are part of the design, not polish added later.

## Development notes

[Development notes](docs/development-notes.md) record real decisions behind current components: what we tried first, what looked wrong in use, what we changed, and how a reader can reproduce the check.

## In this repository

- `docs/development-notes.md` — harder-won lessons from component work.
- `LICENSE` — the MIT license for this repository.

## Film and brand assets

- [Watch the 32-second product film](https://boringui.dev/brand/boringui.mp4)
- [Brand page and downloads](https://boringui.dev/brand/)

## Contributing

Found a bug or have an idea? Please [open an issue](https://github.com/MaybeMonad/boringui.dev/issues/new) or submit a pull request.

For component changes, include the states you actually checked — hover, pressed, loading, disabled, keyboard focus, and reduced motion where they apply. If a change adapts upstream work, name the source and keep its license notice with the component.

## License

Boring UI is licensed under the [MIT License](LICENSE). Some current components are adapted from other open-source work; their registry entries identify the source and applicable license. Please preserve those notices when redistributing individual files.
