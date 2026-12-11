# BiteMenus v1.4

BiteMenus now runs on Minecraft 26.4.

## Changed
- **Minecraft 26.4:** BiteMenus builds against the 26.4 Paper API and declares `api-version: 26.4`, so it needs a 26.4 server (Paper or Purpur). Servers still on 26.3 should stay on v1.3.
- **Developer API:** published on JitPack as `com.github.bite-size:BiteMenus:v1.4`. The README listed `com.github.bite-size.BiteMenus:bitemenus-api`, which JitPack never served; it now gives the working coordinate. Nothing in the API changed, so plugins built against v1.3 keep working. Bump the dependency to compile against 26.4.

## Upgrading from v1.3
Swap the jar. There are no config, `messages.yml` or menu file changes.
