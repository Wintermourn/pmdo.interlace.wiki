Taxon uses files to determine tags and their contents. Tags sit in the `Data/` directory of your mod, inside a folder aptly named `Tags/`.
Due to quests having variations, tags are defined on a per-quest basis, with the exception of the base game. 
- **For globally available tags**, your files would be in `Data/Tags/origin/`.
- **For tags available to a specific Quest**, your files would be in `Data/Tags/[Quest Namespace]/`.

The name of a tag and the data it contains depends on its path afterwards:
- for a global Item tag called `tms`, you would make a file at `Data/Tags/origin/Item/tms.json`.
- for a global Monster tag called `dual/grass/fire`, you would make a file at `Data/Tags/origin/Monster/dual/grass/fire.json`.

To fill out your tag, you have three options:
- [`values`](#Values) to add specific IDs
- [`remove_values`](#Remove-Values) to remove specific IDs
- [`scans`](#Scanning) to add IDs based off of data.

# Values
type: `string[]`
Insert IDs into this array to add IDs to the tag.
### Examples
```json
{
  "values": [
    "food_apple",
    "food_banana"
  ]
}
```
# Remove Values
type: `string[]`
Insert IDs into this array to block them from being in the tag.
### Examples
```json
{
  "remove_values": [
    "food_apple",
    "food_banana"
  ]
}
```

# Scanning
type: `object[]`
Inserts IDs into the tag based on the data available.

## Keys and Targetting
Keys inside of each object navigate the data available and can be used to perform various tests.
Keys inside of the base object must start with one of the following:
- `Object.` to scan the full data
- `Summary.` to scan EntrySummary data
- `Form.`, exclusive to Monster tags, to scan monster form data
Text after the prefixes listed above will be used as paths to navigate and read through the data. For example, `Summary.Name.DefaultText` will target the english name of any data, while `Form.Element1` will target the first element of every monster's forms.

## Testing
To test data, you have several options depending on what you set the value of your target key to.
- If set to a number, boolean, or string, and the target data is the same type, it will create an equality test (e.g. `is 5 = 5`)
  - `(NYI)` If set to an array, it will create a test to match any of the included values
- If set to an object with a `type` key, it will run a test of the same type (e.g. `"type": "string.starts_with"` will make a prefix test)
  - Some tests require specific properties, [listed below](#tests)

# Reference
## Tests
### String Prefix
- Type Name: `string.starts_with`
- Valid Data: `string`
- Properties: `{ value: string }`
- Example:
```json
[{
  "Summary.Name.DefaultText": {
    "type": "string.starts_with",
    "value": "TM "
  }
}]
```
### String Suffix
- Type Name: `string.ends_with`
- Valid Data: `string`
- Properties: `{ value: string }`
### String Contains
- Type Name: `string.contains`
- Valid Data: `string`
- Properties: `{ value: string }`
### Contains Type
Checks if data contains an entry with a type that matches what `class` would find. If `value` is present, continues scanning the data for if it matches.
- Type Name: `contains`
- Valid Data: `object[], List<object>`
- Properties: `{ class: string, value: Scan }`
- Example: [tms.json](../tree/master/components/taxon/examples/Data/Tags/origin/Item/tms.json) &nbsp; [fills_belly.json](../tree/master/components/taxon/examples/Data/Tags/origin/Item/fills_belly.json)
### Not Empty
Checks if data has at least one entry or character
- Type Name: `not_empty`
- Valid Data: `string, object[], List<object>`
- Example: [starter-element.lua](../tree/master/components/taxon/examples/Script/taxon-examples/starter-element.lua)
### Greater Than
- Type Name: `greater_than`
- Valid Data: `number`
- Properties: `{ value: number }`
- Example: [fills_belly.json](../tree/master/components/taxon/examples/Data/Tags/origin/Item/fills_belly.json)
### Less Than
- Type Name: `less_than`
- Valid Data: `number`
- Properties: `{ value: number }`
### Is Not
- Type Name: `not`
- Valid Data: `string, number, boolean`
- Properties: `{ value: string|number|boolean }`