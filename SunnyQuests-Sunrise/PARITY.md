# Parity audit: SunnyQuests

Audited 2026-12-05. Original: the SunnyQuests specification (revision 10, accepted 2026-11-24, not yet published; its public tracker is sunrise-org/SunnyQuests#1).

**Parity: 0% (0 of 44 rows are Same).**

Same 0, Differs 0, Missing 27, Engine-blocked 17, Untested 0.

Parity is the number of Same rows divided by all rows, rounded to a whole number. A row without test or in-game evidence is Untested and does not count as Same.

Audited only against the public tracker and the Sunrise API status list; no FTB source was used. The repository sunrise-org/SunnyQuests is empty and the tracker says implementation has not started, so every row is Missing or Engine-blocked.

| Area | Feature | Status | Notes |
|---|---|---|---|
| Specified feature | Mod skeleton: manifest, the three upstream namespaces, every registered id | Missing | Implementation has not started. |
| Specified feature | Placeholder assets, then original art (#21) | Missing | Implementation has not started. |
| Specified feature | Library: both data-file dialects, read and write | Missing | Implementation has not started. |
| Specified feature | Library: config files | Missing | Implementation has not started. |
| Specified feature | Library: expression language | Missing | Implementation has not started. |
| Specified feature | Library: icon and colour strings | Missing | Implementation has not started. |
| Specified feature | Library: stages and permission services | Missing | Implementation has not started. |
| Specified feature | Library: sidebar buttons | Missing | Implementation has not started. |
| Specified feature | Teams: model, ranks, properties, storage | Missing | Implementation has not started. |
| Specified feature | Teams: commands | Missing | Implementation has not started. |
| Specified feature | Teams: messages and synchronisation | Missing | Implementation has not started. |
| Specified feature | Quests: the quest book, read on both lines and written in the newest form | Missing | Implementation has not started. |
| Specified feature | Quests: team progress, completion and dependencies | Missing | Implementation has not started. |
| Specified feature | Quests: every task type | Missing | Implementation has not started. |
| Specified feature | Quests: every reward type, reward tables, loot crates, commands | Missing | Implementation has not started. |
| Specified feature | Quests: blocks, block entities and items, with conversion of the 1.21.1 forms | Missing | Implementation has not started. |
| Specified feature | World transfer: recognising a source and the source declaration | Missing | Implementation has not started. |
| Specified feature | World transfer: records and import | Missing | Implementation has not started. |
| Specified feature | World transfer: config files and key bindings | Missing | Implementation has not started. |
| Specified feature | World transfer: operator controls | Missing | Implementation has not started. |
| Specified feature | Retained values and durable writes | Missing | Implementation has not started. |
| Specified feature | Player screens: the quest book | Missing | Implementation has not started. |
| Specified feature | Player screens: team screens and shared UI | Missing | Implementation has not started. |
| Specified feature | Theme files | Missing | Implementation has not started. |
| Specified feature | Edit mode and every editing operation, with undo | Missing | Implementation has not started. |
| Specified feature | Fixtures and reference observations | Missing | Implementation has not started. |
| Specified feature | Acceptance tests A1 to A31 on the fixtures | Missing | Implementation has not started. |
| Sunrise API prerequisite B-1 | Scroll container for mod screens | Engine-blocked | [sunrise-org/sunrise#5437](https://github.com/sunrise-org/sunrise/issues/5437). |
| Sunrise API prerequisite B-2 | Canvas that pans and zooms (the quest map) | Engine-blocked | [sunrise-org/sunrise#5480](https://github.com/sunrise-org/sunrise/issues/5480). |
| Sunrise API prerequisite B-3 | Multi-line edit box with input-method composition | Engine-blocked | [sunrise-org/sunrise#5481](https://github.com/sunrise-org/sunrise/issues/5481). |
| Sunrise API prerequisite B-5 | Opening a link with the game’s confirmation (the capability is on main; the issue is still open) | Engine-blocked | [sunrise-org/sunrise#5483](https://github.com/sunrise-org/sunrise/issues/5483). |
| Sunrise API prerequisite B-8 | NBT as text (draft PR open) | Engine-blocked | [sunrise-org/sunrise#3591](https://github.com/sunrise-org/sunrise/issues/3591). |
| Sunrise API prerequisite B-10 | Checked file access to the mod’s own folders (draft PR open) | Engine-blocked | [sunrise-org/sunrise#5476](https://github.com/sunrise-org/sunrise/issues/5476). |
| Sunrise API prerequisite B-12 | Permission nodes | Engine-blocked | [sunrise-org/sunrise#992](https://github.com/sunrise-org/sunrise/issues/992). |
| Sunrise API prerequisite B-14 | A block drawn with another block's model | Engine-blocked | [sunrise-org/sunrise#1350](https://github.com/sunrise-org/sunrise/issues/1350). |
| Sunrise API prerequisite B-15 | Lines and polygons in a screen (PR open) | Engine-blocked | [sunrise-org/sunrise#5421](https://github.com/sunrise-org/sunrise/issues/5421). |
| Sunrise API prerequisite B-16 | Renaming ids on world load | Engine-blocked | [sunrise-org/sunrise#1209](https://github.com/sunrise-org/sunrise/issues/1209). |
| Sunrise API prerequisite B-17 | Keeping blocks of an unregistered id | Engine-blocked | [sunrise-org/sunrise#1280](https://github.com/sunrise-org/sunrise/issues/1280). |
| Sunrise API prerequisite A-2 | A player’s advancement and criteria state, write side | Engine-blocked | [sunrise-org/sunrise#4750](https://github.com/sunrise-org/sunrise/issues/4750). |
| Sunrise API prerequisite A-4 | Transfer results like the Java endpoints | Engine-blocked | [sunrise-org/sunrise#5456](https://github.com/sunrise-org/sunrise/issues/5456). |
| Sunrise API prerequisite A-5 | Data version and server brands from before the upgrade | Engine-blocked | [sunrise-org/sunrise#5457](https://github.com/sunrise-org/sunrise/issues/5457). |
| Sunrise API prerequisite A-6 | Mod block entity data and item components reach the mod as stored | Engine-blocked | [sunrise-org/sunrise#5458](https://github.com/sunrise-org/sunrise/issues/5458). |
| Sunrise API prerequisite A-8 | A mod’s own data fix in the world upgrade | Engine-blocked | [sunrise-org/sunrise#5460](https://github.com/sunrise-org/sunrise/issues/5460). |
| Sunrise API prerequisite A-9 | options.txt lines Sunrise does not declare | Engine-blocked | [sunrise-org/sunrise#5461](https://github.com/sunrise-org/sunrise/issues/5461). |
