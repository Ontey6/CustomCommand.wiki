# Full Structure
A structure with the default paths. (v2.0)

```yaml
<command_name>:
  # metadata
  namespace: '<namespace>' # default: set in config defaults
  command: '<command_name>' # default: section name
  description: '<description>' # default: set in config defaults
  usage: '<usage>' # default: set in config defaults
  permission: '<permission>' # default: set in config defaults
  permission-required: true # default: true
  aliases: []
  args: {}
  tab: {}
  no-tab: players # default: set in config
  condition: '<condition>'
  condition-error: '<condition_error>'
  warmup: 10 # default: 0
  cooldown: 10 # default: 0
  replacements:
    name: '<replacement>'
  language: {}

  # actions
  message: '<message>'
  broadcast: '<broadcast>' # normal broadcast
  broadcast: # advanced broadcast
    range: 10 # default: -1
    include-sender: true # default: true
    include-console: false # default: false
    permission: '<permission>'
    condition: '<condition>'
    broadcast: '<broadcast>'
  commands: '<command>'
  url-call:
    url: '<url>'
    user-agent: '<user_agent>'
    json-path: '<json-path>'
    after: {}

  # Misc
  signatures:
    <ignored_name>:
      regex: '<regex>'
      command: {}
```