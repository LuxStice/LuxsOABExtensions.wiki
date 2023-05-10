# Basics
LOABE uses .cfg files formatted in JSON to configure what parts should be what sizes (lets call them `LOABEPartData`s), to make life easier for modders, a struct called LOABEPartDataCollection was also added.

This file needs to be placed anywhere inside the plugins folder, but the best practice is to maintain it in `YourModFolder/LOABE.cfg`, as just shown, the file should end with **LOABE.cfg** (So you could have ie: `sorry/SORRY_LOABE.cfg`).

## Example file
```json
{
  "mod": "YourModName",
  "LOABEPartData": [
    {
      "LOABESizeID": "13",
      "partNames": [
        "partName1"
      ]
    },
    {
      "LOABESizeID": "[SM]",
      "partNames": [
        "partName3",
        "partName4"
      ]
    },
    {
      "LOABESizeID": "SMALL+",
      "partNames": [
        "partName5",
        "partName6",
        "partName7",
        "partName8",
        "partName9",
        "partName10"
      ]
    }
  ]
}
```
# LOABEPartDataCollection
A helper struct that allows for modders to put various changes inside one .cfg file.

## Properties
* `mod` - string - Your mod's name. currently it only affects logging (might be helpful to diagnose why your `LOABE.cfg` isn't working).
* `LOABEPartData` - Collection of [LOABEPartData](https://github.com/LuxStice/LuxsOABExtensions/wiki/LOABEParts#LOABEPartData)s - This is a list that holds all of yours changes

# LOABEPartData
A struct holding all the parts and their target sizes.

## Properties
* `LOABESizeID` - string - This holds an identifier for which [LOABESize](https://github.com/LuxStice/LuxsOABExtensions/wiki/Sizes#LOABESize) the parts on this `LOABEPartData` should be set to. Goes as folows
  * `LOABESize.ID` - "1", "12", "123" - Should be all numbers. The parser will detect it if its Parseable into an `int`
  * `LOABESize.AbbreviatedName` - "[XS]", "[SM]", "[Mk2]" - The parser will detect if the text is enclosed by square brackets (`[`text`]`)
  * `LOABESize.FullName` - "X-Small", "Small", "MARK2" - As a last case, the parser will look for the full name of the `LOABESize`
* `partNames` - Collection of strings - all the `partName`s that should be set to the `LOABESizeID`s size. Each `partName` needs to be enclosed in quotation marks (`"`text`"`) separated by commas (`"partName1", "partName2", "partName3"`)

# How to add a LOABE config to my mod
1. Create a .cfg file based on the configuration shown in [here](https://github.com/LuxStice/LuxsOABExtensions/wiki/LOABEParts#example-file).
2. Rename your .cfg to end with `LOABE.cfg`. (ie: FlightPlan_LOABE.cfg)
3. Paste that .cfg into `BepInEx/plugins/_YourModFolder_/`.
4. Enjoy your LOABE support!