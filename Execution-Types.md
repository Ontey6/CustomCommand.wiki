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
      <td>actionbar</td>
      <td>Displays a message on the player's action bar, optionally broadcasting it to everyone.</td>
      <td><pre><code class="language-yaml">type: "actionbar"
actionbar:
  actionbar: "<green>Welcome!</green>" # Required
  broadcast: false # Optional (default: false)</code></pre></td>
    </tr>
    <tr>
      <td>boss_bar</td>
      <td>Displays a customizable boss bar with progress, color, overlay, flags, and a duration.</td>
      <td><pre><code class="language-yaml">type: "boss_bar"
boss-bar:
  name: "<red>Boss Health</red>" # Required
  progress: 1.0 # Required (float 0.0 to 1.0)
  color: "RED" # Required (BossBar.Color enum)
  overlay: "PROGRESS" # Optional (BossBar.Overlay enum, default: PROGRESS)
  flags: # Optional list of BossBar.Flag enums
    - "DARKEN_SCREEN"
  stay-ticks: 100 #Required duration in ticks (-1 for staying for ever)
  broadcast: false # Optional (default: false)</code></pre></td>
    </tr>
    <tr>
      <td>command</td>
      <td>Executes one or multiple commands either as the console or player, with an option to broadcast.</td>
      <td><pre><code class="language-yaml">type: "command"
command:
  command: "say Hello" # Required if commands list is absent
  commands: # Can be used instead of a single 'command'
    - "give @s diamond 1"
    - "heal @s"
  run-as-console: true # Optional (default: false)
  broadcast: false # Optional (default: false)</code></pre></td>
    </tr>
    <tr>
      <td>javascript</td>
      <td>Evaluates inline JavaScript code directly upon execution.</td>
      <td><pre><code class="language-yaml">type: "javascript"
javascript: "() => sender.sendMessage('Hello from JS!');" # Required</code></pre></td>
    </tr>
    <tr>
      <td>javascript_reference</td>
      <td>Executes a JavaScript script referenced from an external file in CustomCommand/javascript.</td>
      <td><pre><code class="language-yaml">type: "javascript_reference"
javascript-file: "my_script.js" # Required</code></pre></td>
    </tr>
    <tr>
      <td>message</td>
      <td>Sends a chat message to the player, optionally broadcasting it.</td>
      <td><pre><code class="language-yaml">type: "message"
message:
  message: "<yellow>Command executed successfully!</yellow>" # Required
  broadcast: false # Optional (default: false)</code></pre></td>
    </tr>
    <tr>
      <td>title</td>
      <td>Displays a screen title with an optional subtitle and display timing settings.</td>
      <td><pre><code class="language-yaml">type: "title"
title:
  title: "<bold><gold>VICTORY!</gold></bold>" # Required
  subtitle: "<gray>You won the game!</gray>" # Optional
  times: # Optional timing settings (currently set values are the defaults)
    fade-in: "10t"
    stay: "70t"
    fade-out: "20t"
  broadcast: false # Optional (default: false)</code></pre></td>
    </tr>
  </tbody>
</table>