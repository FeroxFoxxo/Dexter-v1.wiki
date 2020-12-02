# Introduction

The style portion describes the preferred style for code written as part of the Dexter project.

The primary goal of these style guidelines is to improve code readability so that everyone, whether reading the code for the first time or maintaining it for years, can quickly determine what the code does. Secondary goals are to design systems that are simple, to increase the likelihood of catching bugs quickly, and avoiding arguments when there are disagreements over subjective matters.

In some cases (for example, line wrapping around if statements) the C# style guide differs from the Dexter guide. For Dexter project code, the Dexter guide governs. The differences are a result of slightly different priorities. The Dexter guide is designed for making code highly readable even to people who have never seen the code before and are new to C#.

## New Line Formatting

In general, the **new line** formatting options in Visual Studio should be **turned off**. This is to provide greater readability. 

1. To do this, go to Tools -> Options in Visual Studio.

2. Scroll down and open the Text Editor option.

3. From the Text Editor option, go to C# -> Code Style -> Formatting -> New Lines.

4. Turn off **all the new line options** for both braces, keywords and expressions.

## Code Styling

### Avoid using if chains or ?: or == with enum values

Use `switch` if you are examining an enum, since the analyzer will warn you if you missed any of the values when you use switch. Unused values can be grouped together with a single break or return as appropriate.

### Avoid using var and dynamic

All variables and arguments are typed; avoid `dynamic` or `Object` in any case where you could figure out the actual type. Always specialize generic types where possible. Explicitly type all list and map literals. Give types to all parameters, even in closures and even if you don’t use the parameter.

## Naming

### Use PascalCase

In general, all naming conventions in Dexter use PascalCase. This includes classes, private and public variables and methods.

If a parameter variable name interferes with a variable in the class, use this.Variable // Variable.

### Avoid abbreviations

Unless the abbreviation is more recognizable than the expansion (e.g. XML, HTTP, JSON), expand abbreviations when selecting a name for an identifier. In general, avoid one-character names unless one character is idiomatic (for example, prefer Index over i, but prefer x over horizontalPosition).

### Capitalize identifiers consistent with their spelling

If a word is correctly spelled (according to our sources of truth as described in the previous section) as a single word, then it should not have any inner capitalization or spaces.

## Comments

### Avoid checking in comments that ask questions

Find the answers to the questions, or describe the confusion, including references to where you found answers.

If commenting on a workaround due to a bug, also leave a link to the issue and a TODO to clean it up when the bug is fixed.

## Documentation

### Use /// for public-quality private documentation

In general, private code can and should also be documented. If that documentation is of good enough quality that we could include it verbatim when making the class public (i.e. it satisfies all the style guidelines), then you can use /// for those docs, even though they’re private.

Documentation of private APIs that is not of sufficient quality should only use //. That way, if we ever make the corresponding class public, those documentation comments will be flagged as missing, and we will know to examine them more carefully.

Feel free to be conservative in what you consider "sufficient quality". It’s ok to use // even if you have multiple paragraphs of documentation; that’s a sign that we should carefully rereview the documentation when making the code public.

### XML documentation

XML documentation comments use triple forward slashes (///) and an XML formatted comment body. For example:

```cs
/// <summary>
/// This class does something.
/// </summary>
public class SomeClass
{
}
```

This code is automatically generated and thus is required to be filled out once you write `///` above a field.
