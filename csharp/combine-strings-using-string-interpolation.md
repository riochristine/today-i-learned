# Combine Strings Using String Interpolation

**Date learned:** August 23, 2026  
**Topic:** C# string interpolation

## What Is String Interpolation?

String interpolation is a way to combine text, variables, and expressions into one formatted string.

An interpolated string:

1. Begins with the `$` symbol.
2. Uses quotation marks for the string.
3. Places variables or expressions inside curly braces `{}`.

Basic syntax:

```csharp
$"Text {variable}"
```

## Simple Example

```csharp
string firstName = "Bob";
string message = $"Hello {firstName}!";

Console.WriteLine(message);
```

Output:

```text
Hello Bob!
```

The value stored in `firstName` is inserted where `{firstName}` appears.

## Simple Analogy

String interpolation is like filling in a sentence with blanks:

```text
Hello, ______!
```

The variable supplies the missing value:

```text
Hello, Bob!
```

In C#, the template looks like:

```csharp
$"Hello, {firstName}!"
```

The curly braces show C# where a value should be inserted.

## String Concatenation vs. Interpolation

String concatenation joins values using the `+` operator:

```csharp
string message = greeting + " " + firstName + "!";
```

String interpolation places the values directly inside a string template:

```csharp
string message = $"{greeting} {firstName}!";
```

Both approaches can produce the same output, but interpolation is often easier to read when a message contains several variables.

## Using Multiple Variables

Multiple values can be inserted into the same string:

```csharp
int version = 11;
string updateText = "Update to Windows";
string message = $"{updateText} {version}";

Console.WriteLine(message);
```

Output:

```text
Update to Windows 11
```

The values of `updateText` and `version` are inserted into their corresponding curly braces.

## Avoiding an Intermediate Variable

If the formatted message is only used once, it can be passed directly to `Console.WriteLine()`:

```csharp
int version = 11;
string updateText = "Update to Windows";

Console.WriteLine($"{updateText} {version}!");
```

Output:

```text
Update to Windows 11!
```

A separate `message` variable is unnecessary unless the program needs to reuse or modify the message.

## Using Expressions

The curly braces can contain expressions that produce values:

```csharp
int firstNumber = 5;
int secondNumber = 3;

Console.WriteLine($"{firstNumber} + {secondNumber} = {firstNumber + secondNumber}");
```

Output:

```text
5 + 3 = 8
```

C# evaluates `firstNumber + secondNumber` before inserting the result into the string.

## Combining Interpolation and Verbatim Strings

A verbatim string uses the `@` prefix. It allows characters such as backslashes to be written without escaping each one.

String interpolation and verbatim strings can be combined using `$@`:

```csharp
string projectName = "First-Project";

Console.WriteLine($@"C:\Output\{projectName}\Data");
```

Output:

```text
C:\Output\First-Project\Data
```

In this example:

- `$` enables string interpolation.
- `@` treats the backslashes as regular characters.
- `{projectName}` inserts the variable value.

Without a verbatim string, each backslash would normally need to be escaped:

```csharp
Console.WriteLine($"C:\\Output\\{projectName}\\Data");
```

Both versions produce the same path.

## Key Takeaways

- Prefix a string with `$` to enable string interpolation.
- Place variables or expressions inside `{}`.
- Interpolation can be easier to read than joining several values with `+`.
- Multiple variables can be inserted into one string.
- Expressions inside curly braces are evaluated before being inserted.
- A formatted string can be passed directly to `Console.WriteLine()`.
- Combine `$` and `@` when interpolating values inside verbatim strings.
``