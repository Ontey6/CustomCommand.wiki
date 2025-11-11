<details open>
<summary><h1>Macro Strings</summary>
Macro Strings are a utility for logic like conditions and maths.

With them, you can simply evaluate complex conditions and use ternary.

## Condition Evaluation
If you want to display conditions like `<player> == Admin` and you tried it, you got a result like `Ontey == Admin`.

But you probably don’t want that, but rather a boolean, displaying the condition.

You achieve it by using a Macro Strings:
```yaml
message: Admin = $(<player> == Admin)
# output: Admin = true/false
```

Now, you do not always want just a boolean, but rather a nice text.

That is achieved by using Ternary, which follows this Syntax: `$(<condition> ? <true_output> : <false_output>)`

The true and false output are trimmed; spaces on the left and right are removed

Extension of the example before:
```yaml
message: $(<player> == Admin ? &aYou are an admin! : &cYou are not an admin!)
```

## Math operations
With them, you can evaluate simple maths.

For more complex calculations, use the PlaceholderAPI maths extension

Math operations expect the format `number + op + number` and won't be recognized as such otherwise.

<details>
<summary><b>allowed characters</b></summary>

| Operator | Description           |
|----------|-----------------------|
| *        | Multiplication        |
| /        | Division              |
| %        | Remainder of division |
| +        | Addition              |
| ^        | Exponentiation        |
| -        | Subtraction           |

</details>

Example:

`10 + 10` to `20`
</details>

<details open>
<summary><h1>Advanced Coloring</summary>

## Legacy
Format: `\<symbol>\<char>`

The symbol can be either `&` or `§`.

The char determines the color. For  example, `e` is yellow and `a` is green.

If the symbol is an ampersand `&`, you can escape them with either `\&e` or `&&e`.

That is not the case for `§`, as it is the official mojang way of adding colors.

## Mini Message
This format can do way more than just colors, check out their wiki for more information.

## Legacy Hex
Format: `\<symbol>#\<hex>`

The symbol can be `&` or `§`.

The hex can be upper case (`FF00AA`) or lowercase (`ff00aa`).

You can escape these with `\<symbol>#\<hex>`
</details>