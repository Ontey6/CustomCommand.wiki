# About
Alpha release features are features, that are still in alpha development and can either only be downloaded from git-hub or aren't even accessible yet.

# Macro Strings
_might be renamed soon_

Right now, Macro Strings can do 2 things:

## Math operations

Math operations expect the format `number + op + number` and won't be recognized as such otherwise.

The allowed characters are:

| Operator | Description           |
|----------|-----------------------|
| *        | Multiplication        |
| /        | Division              |
| %        | Remainder of division |
| +        | Addition              |
| ^        | Exponentiation        |
| -        | Subtraction           |

Example:

`10 + 10` to `20`

## Ternary

Ternary is like an if statement but much shorter.

Ternary follows this format: `condition ? if true : if false`

If you don't know ternary, if the condition is true, the `if true` output is returned, otherwise it returns `if false`

This is very convenient in this situation, for example:

```yaml
# Conditions
- '<!condition> <arg1>'
- '<!msg>&eYes'
- '<!condition> <arg1> == false'
- '<!msg>&cNo'

# Ternary
- '<!msg>$(<arg1> ? &eYes : &cNo)'
```