### Properties
* `ID` - int - unique id, should be positive and not overlap no other ID (including Stock's ID). Look at the existing IDs in `plugins/luxsoabextensions/Sizes`
* `Diameter` - float - Its not used by the game for now but its a good practice to set this as your `LOABESize`'s diameter
* `AbbreviatedName` - string - Name that will appear on the tag (XS, SM, MD, LG, XL, etc)
* `FullName` - string - Name that will appear when parts are filtered by size on the OAB
* `SortingOrder` - int - Indicates where this `LOABESize` should fall in the ordering of the sizes once the OAB is loaded
* `TagColor` - Color32 - Color of the Tag and text of the `LOABESize`