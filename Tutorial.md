# Creating the first command
First off, think of a command name. For this tutorial, I will just call it 'command-name'
One of the easiest things to start off with are messages, so let's make one.

```yaml
command-name:
  message: 'Hello, World'
```

When you run this command, You should receive a text in chat that says 'Hello, World'.

But let's say you need multiple lines to send to the player.
In that case you can just make message a list.

There have been some problems with keeping the order of lists when having large indents.
This problem only appeared in version 0.01, but I'll warn you, because no code of mine issues this behavior.
It looks like it's a YAML problem, so it might persist

```yaml
command-name:
  message:
    - '------------'
    - 'Hello, World'
    - '------------'
```

Because `message` can be a String or List, I call it a _Field_.