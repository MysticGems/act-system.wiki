# Character sheet

**Key:** `<character key>-Act`

**Values:** Sections are § delimited, fields within sections are ^ delimited

Sections:
* `attributes`: a normalized vector representing resilience, drive, & insight.
* `skills`: A `^` delimited strided list of skill, value pairs (string, float)
* `traits`: A `^` delimited list of traits
* `background`: 
  * `name`: Character name if not the same as display name. Limited to ASCII characters
  * `sex` (for Sex Act!): integer, a bit field for gender and orientation.
    * male: `0x1`
    * female: `0x2`
    * herm/intersex: `0x3` = ( `0x1` & `0x2` )
    * attracted to males: `0x4`
    * attracted to females: `0x8`

# Achievments

**Key:** `<character key>-Achievements`

**Values:** A `^` delimited list of achievements. Keep achievement names short, and use only lowercase characters a-z.

For multi-leveled achievements, use `achievement^level` where level is an integer. Example: Grant the achievement `sephiroth^7` rather than `malkuth§yesod§netzach§hod§tiphereth§chesed§geburah`

When granting achievements, be careful of overwriting ones already attained.

# System Values

**Key:** `character-constants`

**Value:** CSV list of constants used in character sheets. Currently `trait_cost` and `skill_cost` are stored here.

**Key:** `hud-update-pin`

**Value:** The PIN to be used by the `llRemoteLoadScriptPin()` function when updating scripts in user HUDs. This ensures that the updater is compiled for the experience, and therefore that the developer is a known quantity. Storing it in the key/value store also allows for key rotation.


 