# How to add new sizes
LOABE uses .cfg files formatted in JSON to configure its sizes (lets call them `LOABESize`). Using an unique ID, and some more fields it generates the new size. Files are formatted like the example below.
```cs
{
  "ID": 13,
  "Diameter": 0.9375,
  "AbbreviatedName": "XS+",
  "FullName": "XSMALL+",
  "SortingOrder": 15,
  "TagColor": {
    "r": 255,
    "g": 136,
    "b": 42,
    "a": 255
  }
}
```

***

### Properties
* `ID` - int - unique id, should be positive and not overlap no other ID (including Stock's ID). Look at the existing IDs in `plugins/luxsoabextensions/Sizes`
* `Diameter` - float - Its not used by the game for now but its a good practice to set this as your `LOABESize`'s diameter
* `AbbreviatedName` - string - Name that will appear on the tag (XS, SM, MD, LG, XL, etc)
* `FullName` - string - Name that will appear when parts are filtered by size on the OAB
* `SortingOrder` - int - Indicates where this `LOABESize` should fall in the ordering of the sizes once the OAB is loaded
* `TagColor` - Color32 - Color of the Tag and text of the `LOABESize`