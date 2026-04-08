# CLAUDE.md — Arduino Language Reference (reference-en)

## Project Overview

This is the official Arduino Language Reference documentation repository in English. It contains 234 AsciiDoc (`.adoc`) files organized into three main categories that mirror the structure of the published reference at arduino.cc/reference/en.

**This is a documentation-only repository** — there is no source code to build or test locally. All content is written in AsciiDoc markup.

## Repository Structure

```
reference-en/
├── .drone.yml                   # Drone CI pipeline configuration
├── AsciiDoc_sample/             # Templates and examples for contributors
│   ├── AsciiDoc_Dictionary/     # AsciiDoc syntax reference/guide
│   │   ├── AsciiDoc_Template-Dictionary.adoc
│   │   └── attachments/         # Sample images for the dictionary
│   └── Reference_Terms/         # Arduino reference templates
│       ├── AsciiDoc_Template-Single_Entity.adoc    # Template for single functions
│       ├── AsciiDoc_Template-Parent_Of_Entities.adoc  # Template for function groups
│       └── attachments/         # Sample images for the templates
└── Language/                    # All documentation content (234 files)
    ├── Functions/               # Arduino built-in functions
    │   ├── Advanced IO/         # 6 files: noTone, pulseIn, pulseInLong, shiftIn, shiftOut, tone
    │   ├── Analog IO/           # 3 files: analogRead, analogReference, analogWrite
    │   ├── Bits and Bytes/      # 7 files: bit, bitClear, bitRead, bitSet, bitWrite, highByte, lowByte
    │   ├── Characters/          # 13 files: isAlpha, isAlphaNumeric, isAscii, isControl, isDigit, etc.
    │   ├── Communication/       # Parent files + 2 nested libraries
    │   │   ├── Serial/          # 22 files (Serial library methods)
    │   │   └── Stream/          # 14 files (Stream library methods)
    │   ├── Digital IO/          # 3 files: digitalRead, digitalWrite, pinMode
    │   ├── External Interrupts/ # 2 files: attachInterrupt, detachInterrupt
    │   ├── Interrupts/          # 2 files: interrupts, noInterrupts
    │   ├── Math/                # 8 files: abs, constrain, map, max, min, pow, sq, sqrt
    │   ├── Random Numbers/      # 2 files: random, randomSeed
    │   ├── Time/                # 4 files: delay, delayMicroseconds, micros, millis
    │   ├── Trigonometry/        # 3 files: cos, sin, tan
    │   ├── USB/                 # Parent files + 2 nested libraries
    │   │   ├── Keyboard/        # 9 files (Keyboard library methods)
    │   │   └── Mouse/           # 7 files (Mouse library methods)
    │   └── Zero, Due, MKR Family/ # 2 files: analogReadResolution, analogWriteResolution
    ├── Structure/               # Language structure and operators
    │   ├── Arithmetic Operators/ # 6 files: addition, division, modulo, multiplication, remainder, subtraction
    │   ├── Bitwise Operators/   # 6 files: bitAnd, bitNot, bitOr, bitXor, leftShift, rightShift
    │   ├── Boolean Operators/   # 3 files: logicalAnd, logicalNot, logicalOr
    │   ├── Comparison Operators/ # 6 files: equalTo, greaterThan, greaterThanOrEqualTo, lessThan, lessThanOrEqualTo, notEqualTo
    │   ├── Compound Operators/  # 10 files: compoundAddition, compoundBitwiseAnd, compoundBitwiseOr, etc.
    │   ├── Control Structure/   # 10 files: break, continue, doWhile, for, goto, if, ifElse, return, switchCase, while
    │   ├── Further Syntax/      # 6 files: blockComment, curlyBraces, lineComment, semicolon, singleLineComment, void
    │   ├── Pointer Access Operators/ # 2 files: dereference, reference
    │   └── Sketch/              # 2 files: loop, setup
    └── Variables/               # Data types and variables
        ├── Constants/           # 3 files: constants, HIGH, LOW (boolean values, pin levels, etc.)
        ├── Conversion/          # 8 files: byte(), char(), float(), int(), long(), word(), etc.
        ├── Data Types/          # 18 direct files + 1 nested library
        │   └── String/          # String class with 2 subdirectories
        │       ├── Functions/   # 24 files (String methods)
        │       └── Operators/   # 9 files (String operators)
        ├── Utilities/           # 2 files: PROGMEM, sizeof
        └── Variable Scope & Qualifiers/ # 4 files: const, scope, static, volatile
```

## File Format: AsciiDoc

Every documentation file is an AsciiDoc file (`.adoc`) with the following structure:

### 1. Front Matter (YAML — mandatory)

```asciidoc
---
title: functionName()
categories: [ "Functions" ]
subCategories: [ "Digital I/O" ]
---
```

- `categories` must be one of: `"Functions"`, `"Structure"`, or `"Variables"`
- `subCategories` must match an existing subcategory name (e.g., `"Digital I/O"`, `"Arithmetic Operators"`)
- `title_expanded` is used for operator symbols (e.g., writing out "Less Than or Equal To" for `<=`)

### 2. Page Title

```asciidoc
= functionName()
```

### 3. Overview Section (mandatory)

```asciidoc
// OVERVIEW SECTION STARTS
[#overview]
--

[float]
=== Description
// Describe what this Reference term does

[float]
=== Syntax
`functionName(param1, param2)`

[float]
=== Parameters
`param1`: description. Allowed data types: int.

[float]
=== Returns
Nothing  // or describe the return value

--
// OVERVIEW SECTION ENDS
```

### 4. How to Use Section (mandatory)

```asciidoc
// HOW TO USE SECTION STARTS
[#howtouse]
--

[float]
=== Example Code
Brief description of what the example does.

[source,arduino]
----
// Arduino code here
----
[%hardbreaks]

[float]
=== Notes and Warnings
// Optional but encouraged

--
// HOW TO USE SECTION ENDS
```

### 5. See Also Section

```asciidoc
// SEE ALSO SECTION
[#see_also]
--

[float]
=== See also

[role="language"]
* #LANGUAGE# link:../relatedFunction[Related Function]

[role="definition"]
* #DEFINITION# http://external.link[External Resource^]

[role="example"]
* #EXAMPLE# http://arduino.cc/en/Tutorial/Example[Example Tutorial^]

--
// SEE ALSO SECTION ENDS
```

## Two Template Patterns

### Single Entity (for standalone functions/operators)

Use `AsciiDoc_Template-Single_Entity.adoc` for individual functions like `analogWrite`, `delay`, `digitalRead`.

Section anchors used: `[#overview]`, `[#howtouse]`, `[#see_also]`

### Parent of Entities (for function groups/classes)

Use `AsciiDoc_Template-Parent_Of_Entities.adoc` for grouped functions like `Serial`, `Stream`, `Keyboard`. The parent file has a **Functions** section listing all child functions, but no Syntax/Parameters/Returns sections.

Section anchors used: `[#overview]`, `[#functions]`, `[#seealso]`

> **Note**: The See Also anchor differs between templates — `[#see_also]` (with underscore) for Single Entity, and `[#seealso]` (no underscore) for Parent of Entities.

## Key AsciiDoc Conventions

- **Inline code**: Use backticks — `` `functionName()` ``
- **Code blocks**: Use `[source,arduino]` with `----` delimiters
- **Line breaks**: Use `[%hardbreaks]` for explicit line break preservation; use `{empty}+` for blank lines within hardbreak blocks
- **External links** (open in new tab): Append `^` before closing bracket — `http://url[text^]`
- **Internal links** (to other reference pages): Use lowercase paths with `%20` for spaces — `link:../digital%20io/digitalwrite[digitalWrite]`
- **Floating headings**: Use `[float]` before `===` headings to prevent TOC inclusion
- **Section anchors**: Use `[#overview]`, `[#howtouse]`, `[#see_also]` (Single Entity) or `[#overview]`, `[#functions]`, `[#seealso]` (Parent of Entities)
- **Images**: Store in an `attachments/` folder in the same directory as the `.adoc` file. SVG and PNG only, max 200KB. Inline with `image::attachments/filename.png[]`
- **Tables**: Use `|===` syntax with header row
- **Binary literals**: Use `0b` prefix (e.g., `0b00000001`) — **not** the older `B` prefix

## File Naming Conventions

- Use camelCase for function names: `digitalWrite.adoc`, `analogWrite.adoc`
- No parentheses or special characters in filenames
- No spaces in filenames (use camelCase instead)
- Folder names can use spaces and mixed case (e.g., `Digital IO/`, `Arithmetic Operators/`)

## Minimum Required Content

Every reference file must include:
1. Front matter (title, categories, subCategories)
2. Description
3. Example Code (with working Arduino sketch)
4. See Also section (at minimum, other pages of the same subcategory are auto-generated)

## CI/CD Pipeline

Configured in `.drone.yml` at the repository root:

```yaml
pipeline:
  trigger:
    image: plugins/downstream
    server: https://drone.arduino.cc
    secrets: [ downstream_token ]
    repositories:
      - bcmi-labs/reference
    when:
      branch: [master]
      event: push
```

- **CI system**: Drone CI (`https://drone.arduino.cc`)
- **Trigger**: Push events to `master` branch only
- **Action**: Triggers downstream build in `bcmi-labs/reference` repository, which renders and publishes the documentation to arduino.cc
- Contributors do not need to build anything locally — changes go live after merging to `master`

## Development Workflow

1. Create a new `.adoc` file or edit an existing one
2. Choose the appropriate template (`Single Entity` or `Parent of Entities`)
3. Follow the mandatory section structure above
4. Reference an existing issue or open a new one before contributing
5. Submit a pull request for review
6. On merge to `master`, Drone CI auto-publishes to arduino.cc

## Content Guidelines

- Every function should document **board-specific behavior** where applicable (Uno, Nano, Mega, Due, MKR, Leonardo, etc.)
- **Parameters section**: Always specify the allowed data type for each parameter
- **Returns section**: State the return type and possible values, or write `Nothing` for void functions
- **Example Code**: Provide a complete, runnable Arduino sketch (with `setup()` and `loop()` where applicable)
- **Notes and Warnings**: Include caveats, known limitations, hardware-specific notes
- Cross-references use the `#LANGUAGE#`, `#DEFINITION#`, and `#EXAMPLE#` tags to categorize See Also links
- Language reference pages internal link paths must be fully lowercase
- For data types with board-specific sizes (e.g., `int` is 16-bit on AVR, 32-bit on Due/SAMD), document all variants

## AsciiDoc Syntax Reference

The `AsciiDoc_sample/AsciiDoc_Dictionary/AsciiDoc_Template-Dictionary.adoc` file is a comprehensive in-repo AsciiDoc syntax guide covering:
- Paragraphs and line breaks (`[%hardbreaks]`, `{empty}+`, `[space]+`)
- Text styles (bold, italic, highlighted, quoted)
- Links (external with `^`, relative internal, email)
- Lists (unordered `*`, ordered `.`)
- Code blocks (`[source,arduino]` + `----` delimiters)
- Tables (`|===` syntax)
- Images (URL and local `attachments/`)
- Embeds (Gist, YouTube, SlideShare, SoundCloud via iframe)
- Section dividers (`'''`)

Refer to this file when unsure about AsciiDoc markup syntax.

## License

All content is licensed under **Creative Commons Attribution-ShareAlike 3.0 Unported**. All contributions must be submitted under this license.
