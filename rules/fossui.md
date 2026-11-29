# fossui

Rules for writing Flutter UI with the `fossui` package. Paste this section into
your project's `AGENTS.md`, or the rules file your agent reads.

## Import and theme

- One import gives you everything: `import 'package:fossui/fossui.dart';`.
- Register the theme once, then read tokens through `context.fossTheme`. There is
  no `FossApp` wrapper.
  - Material: `MaterialApp(theme: FossThemeData.light.toThemeData(), darkTheme: FossThemeData.dark.toThemeData())`.
  - Cupertino or bare Widgets: `FossTheme(data: FossThemeData.light, child: ...)`.
- Tokens resolve to real Dart types at the access site: `context.fossTheme.typography.lg`
  is a `TextStyle`, `colors.primary` is a `Color`, `radii.md` is a `double`,
  `motion.overlay` is a `Duration`. Do not call a converter on them.

## The rules that keep code compiling

- Variants and sizes are enums, never strings: `FossButtonVariant.primary`,
  `FossButtonSize.md`. Passing `'primary'` will not compile.
- Do not pass `color`, `borderRadius`, or `padding` to a component. They do not
  exist. Change the look through the theme (`FossThemeData`) globally, or the
  component's `style` object for a one-off.
- Icon slots (`leading`, `trailing`, `icon`) take any `Widget`. The package takes
  no icon dependency; pass an icon from whatever set the app already uses.
- Selection groups own the selection, not the individual option:
  - `FossRadioGroup(groupValue: ..., onChanged: ..., children: [FossRadio(...)])`.
  - `FossCheckboxGroup(values: <Set>, onChanged: ..., children: [FossCheckboxItem(...)])`.
- Typed pick controls take typed items: `FossSelect<T>(items: [FossSelectItem(value: ..., label: ...)])`,
  not a list of raw strings.
- Items are data, not widgets: `FossTab`, `FossMenuItem`, `FossBottomNavItem`,
  and `FossSelectItem` take a `String` label. A menu divider is
  `FossMenuItem.separator()` in the same `items` list.
- A trigger that takes its own taps (a `FossButton` with `onPressed`) wins the
  gesture inside `FossMenu`. Pass a `FossMenuController` and point `onPressed`
  at `controller.toggle`.
- Overlays open through a launcher function, not a constructor:
  `showFossDialog(context: ..., builder: ...)`, `showFossDrawer(...)`,
  `showFossAlertDialog(...)`. `showFossToast` needs a `FossToaster` mounted near
  the app root.
- Horizontal `FossTabs` do not scroll. On a phone, keep labels short and few, or
  use the vertical orientation.
- `FossBottomNavBar` adds the bottom safe-area inset itself; do not wrap it in a
  `SafeArea`. Its `onChanged` also fires on a tap of the current destination.

## The full component reference

Every component, with its enums, companion params, launcher functions, and the
token families, is in `reference.md` beside this file. Consult it for the exact
constructor of any component; the rules above are what holds across all of them.

If the fossui MCP server is connected, it serves the same content on demand:
`get_setup` for wiring, `get_component(<name>)` for one component's full API (it
also resolves a companion or enum name like `FossRadioGroup` to its owner),
`get_theme_tokens` for token types, and `search` to find a component or token
family.
