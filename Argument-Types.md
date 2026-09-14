A substantial part of this is AI generated.

| Identifier (Key) | Description | Example (YAML) |
|---|---|---|
| word | Parses a single word string with no spaces. | yaml<br>type: "word"<br># argument: {}<br> |
| string | Parses a quoted string or a single word. | yaml<br>type: "string"<br># argument: {}<br> |
| varargs_string | Greedily parses all remaining input text as a single string. | yaml<br>type: "varargs_string"<br># argument: {}<br> |
| boolean | Parses a boolean true or false value. | yaml<br>type: "boolean"<br># argument: {}<br> |
| integer | Parses a whole number within an optional min/max range. | yaml<br>type: "integer"<br>argument:<br>  min: 1 # Optional minimum<br>  max: 100 # Optional maximum<br> |
| long | Parses a 64-bit integer within an optional min/max range. | yaml<br>type: "long"<br>argument:<br>  min: 1 # Optional minimum<br>  max: 1000000 # Optional maximum<br> |
| float | Parses a single-precision floating-point number within an optional min/max range. | yaml<br>type: "float"<br>argument:<br>  min: 0.0 # Optional minimum<br>  max: 1.0 # Optional maximum<br> |
| double | Parses a double-precision floating-point number within an optional min/max range. | yaml<br>type: "double"<br>argument:<br>  min: 0.0 # Optional minimum<br>  max: 100.0 # Optional maximum<br> |
| entity | Target selector that resolves to a single entity. | yaml<br>type: "entity"<br># argument: {}<br> |
| entities | Target selector that resolves to one or multiple entities. | yaml<br>type: "entities"<br># argument: {}<br> |
| player | Target selector or name that resolves to a single online player. | yaml<br>type: "player"<br># argument: {}<br> |
| players | Target selector that resolves to one or multiple online players. | yaml<br>type: "players"<br># argument: {}<br> |
| player_profiles | Target selector or name resolving to player profiles (works for offline players). | yaml<br>type: "player_profiles"<br># argument: {}<br> |
| block_position | Block coordinate triplet (x, y, z) formatted as integers. | yaml<br>type: "block_position"<br># argument: {}<br> |
| column_block_position | 2D column block coordinate pair (x, z) formatted as integers. | yaml<br>type: "column_block_position"<br># argument: {}<br> |
| block_in_world_predicate | A predicate test matching block states or tags in the world. | yaml<br>type: "block_in_world_predicate"<br># argument: {}<br> |
| fine_position | Precise continuous coordinate triplet (x, y, z) as floating-point numbers. | yaml<br>type: "fine_position"<br>argument:<br>  center-integers: true # Optional (default: false)<br> |
| column_fine_position | Precise continuous 2D column coordinate pair (x, z) as floating-point numbers. | yaml<br>type: "column_fine_position"<br>argument:<br>  center-integers: true # Optional (default: false)<br> |
| rotation | Two-value rotation representing yaw and pitch angles. | yaml<br>type: "rotation"<br># argument: {}<br> |
| angle | A relative or absolute angle value. | yaml<br>type: "angle"<br># argument: {}<br> |
| axes | Coordinate axes selection (e.g., x, xy, xyz). | yaml<br>type: "axes"<br># argument: {}<br> |
| block_state | A block state specification, including block type and properties. | yaml<br>type: "block_state"<br># argument: {}<br> |
| item_stack | An item type along with optional NBT/components data. | yaml<br>type: "item_stack"<br># argument: {}<br> |
| item_predicate | A predicate used to test and match item stacks. | yaml<br>type: "item_predicate"<br># argument: {}<br> |
| named_color | A standard Minecraft named formatting color (e.g., red, blue). | yaml<br>type: "named_color"<br># argument: {}<br> |
| hex_color | A custom RGB color in hexadecimal notation (e.g., #FF5555). | yaml<br>type: "hex_color"<br># argument: {}<br> |
| component | A text component formatted as JSON. | yaml<br>type: "component"<br># argument: {}<br> |
| style | Formatting styles for text components as JSON. | yaml<br>type: "style"<br># argument: {}<br> |
| signed_message | A cryptographically signed chat message string. | yaml<br>type: "signed_message"<br># argument: {}<br> |
| scoreboard_display_slot | A valid scoreboard display slot (e.g., sidebar, belowName). | yaml<br>type: "scoreboard_display_slot"<br># argument: {}<br> |
| namespaced_key | A standard key identifier in namespace:value format. | yaml<br>type: "namespaced_key"<br># argument: {}<br> |
| key | A resource key identifier. | yaml<br>type: "key"<br># argument: {}<br> |
| integer_range | An integer range value (e.g., 1..5, 10..). | yaml<br>type: "integer_range"<br># argument: {}<br> |
| double_range | A floating-point double range value (e.g., 1.5..5.5). | yaml<br>type: "double_range"<br># argument: {}<br> |
| world | A loaded world/dimension instance. | yaml<br>type: "world"<br># argument: {}<br> |
| game_mode | A valid Minecraft gamemode (e.g., survival, creative). | yaml<br>type: "game_mode"<br># argument: {}<br> |
| height_map | A world heightmap type (e.g., world_surface, ocean_floor). | yaml<br>type: "height_map"<br># argument: {}<br> |
| uuid | A valid Universally Unique Identifier string. | yaml<br>type: "uuid"<br># argument: {}<br> |
| objective_criteria | A valid scoreboard objective criteria name. | yaml<br>type: "objective_criteria"<br># argument: {}<br> |
| entity_anchor | An entity anchor point (e.g., feet or eyes). | yaml<br>type: "entity_anchor"<br># argument: {}<br> |
| time | A duration value in ticks, seconds, or days with an optional minimum limit. | yaml<br>type: "time"<br>argument:<br>  min-time: 0 # Optional (default: 0)<br> |
| template_mirror | A structure block mirror setting (e.g., none, left_right, front_back). | yaml<br>type: "template_mirror"<br># argument: {}<br> |
| template_rotation | A structure block rotation setting (e.g., none, clockwise_90). | yaml<br>type: "template_rotation"<br># argument: {}<br> |
