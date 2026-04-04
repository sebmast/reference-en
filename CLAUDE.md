# CLAUDE.md — Arduino Language Reference (reference-en)

## Project Overview

This is the official Arduino Language Reference documentation repository in English. It contains ~230 AsciiDoc (`.adoc`) files organized into three main categories that mirror the structure of the published reference at arduino.cc/reference/en.

**This is a documentation-only repository** — there is no source code to build or test locally. All content is written in AsciiDoc markup.

## Repository Structure

```
reference-en/
├── AsciiDoc_sample/             # Templates and examples for contributors
│   ├── AsciiDoc_Dictionary/     # AsciiDoc syntax reference/guide
│   └── Reference_Terms/         # Arduino reference templates
│       ├── AsciiDoc_Template-Single_Entity.adoc    # Template for single functions
│       └── AsciiDoc_Template-Parent_Of_Entities.adoc  # Template for function groups
└── Language/                    # All documentation content (~230 files)
    ├── Functions/               # Arduino built-in functions
    │   ├── Advanced IO/
    │   ├── Analog IO/
    │   ├── Bits and Bytes/
    │   ├── Characters/
    │   ├── Communication/
    │   ├── Digital IO/
    │   ├── External Interrupts/
    │   ├── Interrupts/
    │   ├── Math/
    │   ├── Random Numbers/
    │   ├── Time/
    │   ├── Trigonometry/
    │   ├── USB/
    │   └── Zero, Due, MKR Family/
    ├── Structure/               # Language structure and operators
    │   ├── Arithmetic Operators/
    │   ├── Bitwise Operators/
    │   ├── Boolean Operators/
    │   ├── Comparison Operators/
    │   ├── Compound Operators/
    │   ├── Control Structure/
    │   ├── Further Syntax/
    │   ├── Pointer Access Operators/
    │   └── Sketch/
    └── Variables/               # Data types and variables
        ├── Constants/
        ├── Conversion/
        ├── Data Types/
        ├── Utilities/
        └── Variable Scope & Qualifiers/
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

## Key AsciiDoc Conventions

- **Inline code**: Use backticks — `` `functionName()` ``
- **Code blocks**: Use `[source,arduino]` with `----` delimiters
- **Line breaks**: Use `[%hardbreaks]` for explicit line break preservation
- **External links** (open in new tab): Append `^` before closing bracket — `http://url[text^]`
- **Internal links** (to other reference pages): Use lowercase paths with `%20` for spaces — `link:../digital%20io/digitalwrite[digitalWrite]`
- **Floating headings**: Use `[float]` before `===` headings to prevent TOC inclusion
- **Section anchors**: Use `[#overview]`, `[#howtouse]`, `[#see_also]`
- **Images**: Store in an `attachments/` folder in the same directory as the `.adoc` file. SVG and PNG only, max 200KB. Inline with `image::attachments/filename.png[]`

## File Naming Conventions

- Use camelCase for function names: `digitalWrite.adoc`, `analogWrite.adoc`
- No parentheses or special characters in filenames
- No spaces in filenames (use camelCase instead)
- Folder names can use spaces and mixed case (e.g., `Digital IO/`, `Arithmetic Operators/`)

## Two Template Patterns

### Single Entity (for standalone functions/operators)

Use `AsciiDoc_Template-Single_Entity.adoc` for individual functions like `analogWrite`, `delay`, `digitalRead`.

### Parent of Entities (for function groups/classes)

Use `AsciiDoc_Template-Parent_Of_Entities.adoc` for grouped functions like `Serial`, `Stream`, `Keyboard`. The parent file has a **Functions** section listing all child functions, but no Syntax/Parameters/Returns sections.

## Minimum Required Content

Every reference file must include:
1. Front matter (title, categories, subCategories)
2. Description
3. Example Code (with working Arduino sketch)
4. See Also section (at minimum, other pages of the same subcategory are auto-generated)

## CI/CD Pipeline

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

## License

All content is licensed under **Creative Commons Attribution-ShareAlike 3.0 Unported**. All contributions must be submitted under this license.
