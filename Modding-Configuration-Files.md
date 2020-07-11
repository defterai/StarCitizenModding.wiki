# Sections

## `Bugfix` section

Section for bugfix patches which fix some game issues

List of attributes:
* `enabled` - Enable this section and all bugfix in it. Possible values: `"true"` / `"false"`

List of entries:
* `StackCorruption1` - Fix issue with stack corruption in some places if using localization with long text. Example: `<StackCorruption1 />`

## `Font` section

Section for configure 3D font mapping (inner through font)
If enabled it should contains all needed code point mappings since it fully replace original game 3D font mapping.

List of attributes:
* `enabled` - Enable this section and font mapping in it. Possible values: `"true"` / `"false"`

List of entries:
* `Letter` - Map UTF-8 code point to group name in 3D font file. Example: `<Letter code="65" name="A" />`