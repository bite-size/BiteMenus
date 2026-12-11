# BiteMenus v1.3

Color fixes, a smaller jar, and a new developer API so other plugins can create, open and extend menus.

## Added
- **Developer API** (`bitemenus-api`, published via JitPack, package `gg.bitesize.menus.api`):
  - `BiteMenusApi` service to look up, open, create and delete menus, and edit them through `MenuView` and an immutable `MenuButton` builder.
  - Custom `[TAG]` button actions and per-player item providers. Both are removed automatically when the registering plugin disables.
  - `MenuOpenEvent`, `ButtonClickEvent` and `MenusReloadedEvent`.
  - Signatures use only Java and Bukkit types, so the relocated Kotlin stdlib stays internal.
- **`provider` button flag** connects a button to an API item provider, so in-game menus can show items drawn by another plugin: `/bm flag <menu> button provider <id>`.
- **`&k` (obfuscated)** color code is now supported. It previously showed as literal text.

## Fixed
- **Legacy color codes:** `&a`, `&b`, `&c`, `&e` and `&f` showed Bitesize brand colors instead of green, aqua, red, yellow and white. This affected menu titles, item names and lore in every release since v1.0.
- **Edit Mode color baking:** closing the editor saved each item's color-parsed copy back to the menu file, which hard-coded the parsed colors. Items you don't change now keep exactly what was stored.
- **Render races:** item providers now render on the main thread, and buttons are snapshotted before the async render, so API and command edits can't race it.

## Changed
- BiteMenus uses the Adventure library bundled with Paper instead of shipping its own copy, so the jar is smaller.

## Upgrading from v1.2
If you used the editor on v1.2, some item names or lore may have been saved with the wrong colors written in as hex codes, such as `#4ECDC4` where you used `&a` or `<green>`. The color fixes can't undo those. Re-color the affected items in-game, or fix their `name`/`lore` lines in `plugins/BiteMenus/menus/`.
