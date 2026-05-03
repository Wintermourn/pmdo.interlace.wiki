# Getting Tags
`taxon.get_tag(type, id): Tag`

# Tag Methods
## `Tag:iterate_keys(): (fun(): string)`
Returns an iterator over all IDs in the tag
## `Tag:get_random_identifier(): string`
Returns a random ID in the tag
## `Tag:__tostring(): string`<br>`tostring(Tag)`
Returns a string with details on the tag.

# Default Tags
There are a few tags included with Taxon that are always generated.
## All Types
### `taxon:released`<br>`taxon:unreleased`
Contains all entries that are/aren't marked as Released
## Monsters
### `taxon:element/[element id]`
Contains every non-Temporary form with a matching Element1 or Element2