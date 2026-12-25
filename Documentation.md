# Loot Generator

Rarities, random affixes, loot tables and a drop simulator. 100% Blueprint.

Everything is set up with Data Assets, so new items, rarities and tables need no code. All logic is in commented Blueprint functions you can open and change. Requires Unreal Engine 5.9 or newer.

## 1. Quick start (5 minutes)

![Loot drops](Screenshot_1_Drops.png)

1. Open `LootGenerator/Demo/Maps/Lvl_LootGeneratorDemo` and press Play.
2. Attack with the left mouse button, press **E** to pick up items and open chests, **I** for the inventory, **U** to change your luck (0, 100, 500), **K** to save, **L** to load.
3. Right-click `LootGenerator/Editor/EUW_LootSimulator` and choose **Run Editor Utility Widget**. Pick a table and press **Simulate**.

## 2. Move it into your project

1. In your Fab library in the Epic Games Launcher, choose **Add to Project** and pick your project. Everything arrives in the folder `Content/LootGenerator`. To copy it from one project to another, right-click this folder and choose **Migrate**.
2. You do not need the demo? Delete `LootGenerator/Demo`. Nothing outside this folder uses it.
3. The demo characters use the **Control Rig** and **Full Body IK** plugins (on in the engine templates). The loot system itself needs no plugins.

| Folder | Content |
| --- | --- |
| `Core` | The system: generator, components, pickup, tooltip, Data Asset classes |
| `Data` | Example items, rarities, affixes, stats and tables. Change or replace them |
| `Editor` | Drop Simulator |
| `Demo` | Example level, enemies, chests, inventory and save game |

## 3. Let your enemies and chests drop loot

1. Open your enemy or chest and add the component `BPC_LootDropper`. Set **Loot Table** and **Loot Level**.
2. When it dies or opens, call `DropLoot` on the component, on the server. Connect **Looter** to the player who gets the loot luck, usually the killer. It may stay empty.
3. Open your player character and add the component `BPC_LootCollector`.

That is all. Items fly out, land, glow in their rarity color, and the player picks them up with E.

> **Tip:** Your enemy is destroyed in the same moment it dies? Set **Spawn Interval** of the dropper to 0, so all items appear at once.

| Setting | Meaning |
| --- | --- |
| Dropper: Fixed Seed | 0 = random. Any other number always drops the same loot, for example for a quest chest |
| Dropper: Pickup Class | Use a child of `BP_LootPickup` for your own look |
| Collector: Luck | Luck of the player. Set it on the server |
| Collector: Pickup Range | Distance in cm |
| Collector: Pickup Key | Turn **Use Built In Key** off to call `TryPickup` from your own input instead |

## 4. Connect your inventory

The system works with any inventory. It only talks to the interface `BPI_LootInventory`.

1. Open your inventory component (or your character). **Class Settings > Implemented Interfaces > Add** `BPI_LootInventory`.
2. `AddLootItem`: put the item into your inventory and return **true**. Return **false** when it is full, then the item stays on the ground.
3. `GetEquippedItem`: return the equipped item the new one would replace, and **Has Item** = true. The tooltip uses it for the comparison. Return false if you do not want a comparison.

The inventory must be on the same actor as `BPC_LootCollector`. A complete example is `Demo/Blueprints/BPC_LootDemoInventory`.

No inventory yet? Bind to the event `OnItemPickedUp` of the collector. It runs on the server with the finished item. Use `OnPickupNotification` and `OnInventoryFull` for messages and sounds on the player's machine.

### What is inside an item

`ST_LootItem` holds the base item, rarity, generated name, level, quantity, rolled base stats, affixes, unique effect and seed. Useful functions of `BFL_Loot`:

| Function | Use |
| --- | --- |
| `GetItemStatTotals` | Base stats and affixes added up per stat. Apply them to your character when the item is equipped |
| `CompareItems` | Stat differences between two items |
| `GetItemPower` | One number to sort by |
| `GetItemTitle`, `GetRarityColor`, `GetAffixText` | For your own UI |
| `GenerateLoot` | Rolls a table without dropping anything, for example for a shop or a quest reward |
| `GenerateSingleItem` | One specific item with random stats |

> **Tip:** Unique effects and affixes with an **Effect Id** (Burn, Freeze, ChainLightning...) are data only. Your combat code checks the id and does the rest.

## 5. Create your own content

Always the same way: right-click in the Content Browser, **Miscellaneous > Data Asset**, and pick the class. Or duplicate an example. Every field has a tooltip.

### New item - class `PDA_LootItem`

1. Set **Item Name**, **Item Type**, **Icon** and **World Mesh**.
2. Add **Base Stats**: the stat and the lowest and highest value at level 1.
3. Add `DA_AffixPool_Gear` to **Affix Pools**, or single affixes to **Extra Affixes**.
4. Gold, potions, quest items: turn **Has Rarity** off.
5. Add the item to a loot table, otherwise it never drops.

New item types are added to the enum `E_LootItemType`.

### New rarity - class `PDA_LootRarity`

1. Set **Rarity Name**, **Color** and **Rank** (a better tier needs a higher rank).
2. Set **Weight**, the chance relative to the other tiers.
3. Set **Min / Max Affixes** and the **Stat Multiplier**.
4. Add it to the list **Rarities** in `DA_RaritySet_Default`, in order from lowest to highest.

### New affix - class `PDA_LootAffix`

1. Set **Name Text** ("Sharp", "of Fire") and **Slot**: a prefix goes before the item name, a suffix after it.
2. Set the **Stat** and its **Min / Max Value**.
3. Optional: **Allowed Item Types**, **Min / Max Item Level**, **Weight**, and a **Custom Description** such as "{value} chance to set enemies on fire".
4. Add it to `DA_AffixPool_Gear`.

A new stat is a Data Asset of the class `PDA_LootStat`.

### New loot table - class `PDA_LootTable`

1. **Guaranteed Drops** always drop. **Random Drops**: each roll picks one line by weight.
2. **Min / Max Rolls** set how many random drops there are. **Nothing Chance** is the chance that a roll drops nothing (0.35 = 35%).
3. **Drop** can be an item or another loot table.
4. A line can have a quantity, a level range and a minimum rarity.
5. **Min Rarity**, **Bonus Luck** and **Level Offset** apply to the whole table, for example for bosses.

## 6. Luck and bad luck protection

Weight of a tier = `Weight x (1 + Luck / 100 x Luck Influence)`. With 100 luck the example legendary has double weight, common stays the same.

The rarity set counts items in a row without a drop of the **Pity Rarity** (Epic in the example) or better. After 20 items its weight grows by 10% per item, after 80 it is guaranteed. The counter is **Pity Counter** on the collector of the player. Turn **Use Pity** off if you do not want this.

## 7. Drop Simulator

![Drop Simulator](Screenshot_5_Simulator.png)

Right-click `EUW_LootSimulator`, **Run Editor Utility Widget**. It rolls any loot table thousands of times with the same generator the game uses, without starting the game.

| Area | Shows |
| --- | --- |
| Rarity | Real share of every tier next to the chance from weight and luck. Minimum rarities and bad luck protection move the real share |
| Items | Drops per roll and the total quantity, for example how much gold a boss gives |
| Affixes | How often each affix appears and its average value |
| Average Stats | Average final value of each stat, affixes included |

Use the same **Seed** before and after a change to compare. 10,000 rolls are a good start; legendary chances need more to settle.

## 8. Multiplayer

- Loot is rolled on the server only and replicated.
- Call `DropLoot` on the server.
- When two players grab the same item, the first one gets it. The server also checks the distance.
- Your inventory has to replicate its own item list, as the demo inventory does.

## 9. Saving

`ST_LootItem` can be stored in a SaveGame as it is. Add an array of `ST_LootItem` to your SaveGame and copy your items in. Save the **Pity Counter** of the collector too. Example: `SaveInventory` and `LoadInventory` in `BPC_LootDemoInventory`.

Items refer to their Data Assets. If you delete one that is still used in a save file, that item becomes empty; check with `IsValidLootItem`.

## 10. Problems?

| Problem | Check |
| --- | --- |
| Nothing drops | Is a Loot Table set? Is `DropLoot` called on the server? Does the table have a high Nothing Chance? Try it in the simulator |
| An item never drops | Is it in the table? Does the loot level fit its Min / Max Level? |
| An affix never appears | Is it in a pool the item uses? Do item type and level fit? |
| E does nothing | Does the player have `BPC_LootCollector`? Is the item closer than Pickup Range? |
| Items disappear on pickup | Your `AddLootItem` returned true without storing the item |
| No comparison in the tooltip | `GetEquippedItem` has to return Has Item = true |

Copyright 2026 vadikdev. The demo characters are Epic Games template content.
