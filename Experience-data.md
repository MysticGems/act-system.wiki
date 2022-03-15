# Character sheet

### Key `<character key>-Act`

### Value

Sections are § delimited, fields within sections are ^ delimited

Sections:
* `attributes`: a normalized vector representing resilience, drive, & insight.
* `skills`: A `^` delimited strided list of skill, value pairs (string, float)
* `traits`: A `^` delimited list of traits
* `sex` (for Sex Act!): integer, a bit field for gender and orientation.
  * male: 0x1
  * female: 0x2
  * herm/intersex: 0x3 = ( 0x1 & 0x2 )
  * attracted to males: 0x4
  * attracted to females: 0x8

# Achievments

### Key: `<character key>`-Achievements

### Values:

A `§` delimited list of achievements. Keep achievement names short, and use only lowercase characters a-z.

For multi-leveled achievements, use `achievement^level` where level is an integer.

When granting achievements, be careful of overwriting ones already attained.
 