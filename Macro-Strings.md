# Macro Strings
A powerful tool to eval conditions and do math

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

## Advanced Condition Evaluation
Ever got annoyed that you can't evaluate expressions like `<player> == admin` to true or false?

Well now you can. Just change it to:

```
$(<player> == admin)
```

## Ternary

Ternary is like an if statement but much shorter.

Ternary follows this format: `condition ? if true : if false`

If you don't know ternary, if the condition is true, the `if true` output is returned, otherwise it returns `if false`

This is very convenient in this situation, for example:

```yaml
# Conditions
- '<condition> <arg1>'
- '<msg>&eYes'
- '<condition> <arg1> == false'
- '<msg>&cNo'

# Ternary
- 'tellraw <player> “$(<arg1> ? &eYes : &cNo)”'
```