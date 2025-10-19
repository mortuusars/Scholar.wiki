_This page is only highlighting **new** changes, it's not a full guide on how to add support for modded booshelf. <br>
But it's not that hard.<br>You can check Scholar's built in resourcepacks for examples. If you have any questions - feel free to reach me out on [Discord](https://discord.gg/FzHKGDW2et) or anywhere alse._

---

### Scholar 1.1.9 introduced some changes to the 'Actual book colors in Chiseled Bookshelves' system.

- Support for modded Chiseled Bookshelves can now be added without changes to the Scholar code, using only a resourcepack.<br>
- Color of an item in a bookshelf is now customizable as well.

To allow for customization of some aspects of a system, Scholar now reads special folder `scholar:chiseled_bookshelf/` in a resourcepack.<br>
**Note:** _Namespace must be `scholar` for it to work. Example path: `ExampleResourcePack/assets/scholar/chiseled_bookshelf/default_colors/file.json`_

Currently there's two features it supports:
- [Default bookshelf slot colors](#default-slot-colors) (tints) - Used when item color cannot be determined. For example Enchanted Book.
- [Item in bookshelf color](#item-colors) - slot tint when the item is placed in a bookshelf.

---

## Default Slot Colors
Path: `<packname>/assets/scholar/chiseled_bookshelf/default_colors/<filename>.json`
_Filename can be anything, but I recommend naming it after the mod you're adding/changing support of, to avoid conflicts._
The file is a map of block id to list of colors. Example:
```json
{
  "minecraft:chiseled_bookshelf": [
    "#1AB8BC",
    "#78B140",
    "#A743E5",
    "#D44A6E",
    "#D57856",
    "#2F6BC6"
  ]
}
```
Color is a string representation of a hex value. `#` is optional.
List can have any number of colors. 
- Colors above slot count are unused
- If list contains less colors than there are slots - these slots will be uncolored.

## Item Colors
Path: `<packname>/assets/scholar/chiseled_bookshelf/item_colors/<filename>.json`
_Filename can be anything, but I recommend naming it after the mod you're adding/changing support of, to avoid conflicts._
The file is a map of item id to a color. Example:
```json
{
  "minecraft:book": "#9C763E"
}
```
Color is a string representation of a hex value. `#` is optional.



