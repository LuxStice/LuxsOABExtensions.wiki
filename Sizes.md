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