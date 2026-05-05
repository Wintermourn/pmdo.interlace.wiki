# Global Functions
## `taxon.get_tag(type, id): Tag`
## `taxon.create_scan_method(type: string, required_properties: {[string]: type|{type: 'array', values: type}|Taxon.RequiredProperties}?, fn: fun(data, scan_info): boolean)`
Adds a scan type to the system, with optional required properties.
## `taxon:rebuild(force: boolean)`
Reload all tags. If force is true, recreates every tag (may take a while).

# Tag Methods
## `Tag:iterate_keys(): (fun(): string)`
Returns an iterator over all IDs in the tag
## `Tag:get(index: integer): string`
Returns a specific identifier in the tag
## `Tag:contains(identifier: string): boolean`
Returns true if the ID is included in the tag
## `Tag:get_form(index: integer): (string, integer)?`
> Only returns if the tag type is `Monster`.
Returns a monster ID and form number in the tag
## `Tag:get_random_form(): (string, integer)?`
> Only returns if the tag type is `Monster`.
Returns a random monster ID and form number
## `Tag:get_random_identifier(): string`
Returns a random ID in the tag
## `Tag:__tostring(): string`<br>`tostring(Tag)`
Returns a string with details on the tag.
## `Tag:__len(): integer`<br>`#Tag`
Returns the number of entries in the tag.

# Default Tags
There are a few tags included with Taxon that are always generated.
## All Types
### `taxon:released`<br>`taxon:unreleased`
Contains all entries that are/aren't marked as Released
## Monsters
### `taxon:element/[element id]`
Contains every non-Temporary form with a matching Element1 or Element2