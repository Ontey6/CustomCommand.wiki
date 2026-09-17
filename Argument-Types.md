A substantial part of this is AI generated.

<table>
  <thead>
    <tr>
      <th>Identifier (Key)</th>
      <th>Description</th>
      <th>Example (YAML)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>word</td>
      <td>Parses a single word string with no spaces.</td>
      <td><pre><code class="language-yaml">type: "word"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>string</td>
      <td>Parses a quoted string or a single word.</td>
      <td><pre><code class="language-yaml">type: "string"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>varargs_string</td>
      <td>Greedily parses all remaining input text as a single string.</td>
      <td><pre><code class="language-yaml">type: "varargs_string"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>boolean</td>
      <td>Parses a boolean true or false value.</td>
      <td><pre><code class="language-yaml">type: "boolean"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>integer</td>
      <td>Parses a whole number within an optional min/max range.</td>
      <td><pre><code class="language-yaml">type: "integer"
argument:
  min: 1 # Optional minimum
  max: 100 # Optional maximum</code></pre></td>
    </tr>
    <tr>
      <td>long</td>
      <td>Parses a 64-bit integer within an optional min/max range.</td>
      <td><pre><code class="language-yaml">type: "long"
argument:
  min: 1 # Optional minimum
  max: 1000000 # Optional maximum</code></pre></td>
    </tr>
    <tr>
      <td>float</td>
      <td>Parses a single-precision floating-point number within an optional min/max range.</td>
      <td><pre><code class="language-yaml">type: "float"
argument:
  min: 0.0 # Optional minimum
  max: 1.0 # Optional maximum</code></pre></td>
    </tr>
    <tr>
      <td>double</td>
      <td>Parses a double-precision floating-point number within an optional min/max range.</td>
      <td><pre><code class="language-yaml">type: "double"
argument:
  min: 0.0 # Optional minimum
  max: 100.0 # Optional maximum</code></pre></td>
    </tr>
    <tr>
      <td>entity</td>
      <td>Target selector that resolves to a single entity.</td>
      <td><pre><code class="language-yaml">type: "entity"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>entities</td>
      <td>Target selector that resolves to one or multiple entities.</td>
      <td><pre><code class="language-yaml">type: "entities"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>player</td>
      <td>Target selector or name that resolves to a single online player.</td>
      <td><pre><code class="language-yaml">type: "player"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>players</td>
      <td>Target selector that resolves to one or multiple online players.</td>
      <td><pre><code class="language-yaml">type: "players"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>player_profiles</td>
      <td>Target selector or name resolving to player profiles (works for offline players).</td>
      <td><pre><code class="language-yaml">type: "player_profiles"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>block_position</td>
      <td>Block coordinate triplet (x, y, z) formatted as integers.</td>
      <td><pre><code class="language-yaml">type: "block_position"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>column_block_position</td>
      <td>2D column block coordinate pair (x, z) formatted as integers.</td>
      <td><pre><code class="language-yaml">type: "column_block_position"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>block_in_world_predicate</td>
      <td>A predicate test matching block states or tags in the world.</td>
      <td><pre><code class="language-yaml">type: "block_in_world_predicate"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>fine_position</td>
      <td>Precise continuous coordinate triplet (x, y, z) as floating-point numbers.</td>
      <td><pre><code class="language-yaml">type: "fine_position"
argument:
  center-integers: true # Optional (default: false)</code></pre></td>
    </tr>
    <tr>
      <td>column_fine_position</td>
      <td>Precise continuous 2D column coordinate pair (x, z) as floating-point numbers.</td>
      <td><pre><code class="language-yaml">type: "column_fine_position"
argument:
  center-integers: true # Optional (default: false)</code></pre></td>
    </tr>
    <tr>
      <td>rotation</td>
      <td>Two-value rotation representing yaw and pitch angles.</td>
      <td><pre><code class="language-yaml">type: "rotation"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>angle</td>
      <td>A relative or absolute angle value.</td>
      <td><pre><code class="language-yaml">type: "angle"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>axes</td>
      <td>Coordinate axes selection (e.g., x, xy, xyz).</td>
      <td><pre><code class="language-yaml">type: "axes"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>block_state</td>
      <td>A block state specification, including block type and properties.</td>
      <td><pre><code class="language-yaml">type: "block_state"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>item_stack</td>
      <td>An item type along with optional NBT/components data.</td>
      <td><pre><code class="language-yaml">type: "item_stack"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>item_predicate</td>
      <td>A predicate used to test and match item stacks.</td>
      <td><pre><code class="language-yaml">type: "item_predicate"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>named_color</td>
      <td>A standard Minecraft named formatting color (e.g., red, blue).</td>
      <td><pre><code class="language-yaml">type: "named_color"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>hex_color</td>
      <td>A custom RGB color in hexadecimal notation (e.g., #FF5555).</td>
      <td><pre><code class="language-yaml">type: "hex_color"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>component</td>
      <td>A text component formatted as JSON.</td>
      <td><pre><code class="language-yaml">type: "component"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>style</td>
      <td>Formatting styles for text components as JSON.</td>
      <td><pre><code class="language-yaml">type: "style"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>signed_message</td>
      <td>A cryptographically signed chat message string.</td>
      <td><pre><code class="language-yaml">type: "signed_message"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>scoreboard_display_slot</td>
      <td>A valid scoreboard display slot (e.g., sidebar, belowName).</td>
      <td><pre><code class="language-yaml">type: "scoreboard_display_slot"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>namespaced_key</td>
      <td>A standard key identifier in namespace:value format.</td>
      <td><pre><code class="language-yaml">type: "namespaced_key"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>key</td>
      <td>A resource key identifier.</td>
      <td><pre><code class="language-yaml">type: "key"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>integer_range</td>
      <td>An integer range value (e.g., 1..5, 10..).</td>
      <td><pre><code class="language-yaml">type: "integer_range"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>double_range</td>
      <td>A floating-point double range value (e.g., 1.5..5.5).</td>
      <td><pre><code class="language-yaml">type: "double_range"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>world</td>
      <td>A loaded world/dimension instance.</td>
      <td><pre><code class="language-yaml">type: "world"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>game_mode</td>
      <td>A valid Minecraft gamemode (e.g., survival, creative).</td>
      <td><pre><code class="language-yaml">type: "game_mode"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>height_map</td>
      <td>A world heightmap type (e.g., world_surface, ocean_floor).</td>
      <td><pre><code class="language-yaml">type: "height_map"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>uuid</td>
      <td>A valid Universally Unique Identifier string.</td>
      <td><pre><code class="language-yaml">type: "uuid"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>objective_criteria</td>
      <td>A valid scoreboard objective criteria name.</td>
      <td><pre><code class="language-yaml">type: "objective_criteria"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>entity_anchor</td>
      <td>An entity anchor point (e.g., feet or eyes).</td>
      <td><pre><code class="language-yaml">type: "entity_anchor"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>time</td>
      <td>A duration value in ticks, seconds, or days with an optional minimum limit.</td>
      <td><pre><code class="language-yaml">type: "time"
argument:
  min-time: 0 # Optional (default: 0)</code></pre></td>
    </tr>
    <tr>
      <td>template_mirror</td>
      <td>A structure block mirror setting (e.g., none, left_right, front_back).</td>
      <td><pre><code class="language-yaml">type: "template_mirror"
# argument: {}</code></pre></td>
    </tr>
    <tr>
      <td>template_rotation</td>
      <td>A structure block rotation setting (e.g., none, clockwise_90).</td>
      <td><pre><code class="language-yaml">type: "template_rotation"
# argument: {}</code></pre></td>
    </tr>
  </tbody>
</table>