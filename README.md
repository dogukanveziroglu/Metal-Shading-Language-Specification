# Metal Shading Language Specification

> Apple Metal Shading Language Specification **Version 4** (2025-10-23) — converted to Markdown for easy reference and LLM consumption.

Metal is Apple's unified shading language for GPU programming on iOS, macOS, tvOS, and visionOS. It is based on **C++17** (Metal 4+) / C++14 (prior versions) with GPU-specific extensions and restrictions.

## Chapters

| # | Chapter | Pages |
|---|---------|-------|
| 1 | [Introduction](ch01-introduction.md) | 11–24 |
| 2 | [Data Types](ch02-data-types.md) | 25–93 |
| 3 | [Operators](ch03-operators.md) | 94–99 |
| 4 | [Address Spaces](ch04-address-spaces.md) | 100–105 |
| 5 | [Function and Variable Declarations](ch05-function-variable-declarations.md) | 106–180 |
| 6 | [Metal Standard Library](ch06-metal-standard-library.md) | 181–314 |
| 7 | [Metal Performance Primitives](ch07-metal-performance-primitives.md) | 315–330 |
| 8 | [Numerical Compliance](ch08-numerical-compliance.md) | 331–344 |
| 9 | [Appendix](ch09-appendix.md) | 345–346 |

## What's in This Repo

This repository contains the full 346-page Metal Shading Language Specification converted chapter by chapter into Markdown. The conversion:

- Preserves all section headings (numbered, hierarchical)
- Renders tables in GitHub-flavored Markdown table syntax
- Wraps code samples in ` ```metal ` fenced blocks
- Keeps all function signatures, type definitions, and API reference content

### Key Topics

- **Data Types** — scalars, vectors, matrices, textures, samplers, buffers, ray-tracing types, tensors, cooperative tensors
- **Address Spaces** — `device`, `constant`, `threadgroup`, `thread`, `ray_data`, `object_data`
- **Function Declarations** — vertex, fragment, kernel, mesh, object, tile, visible, stitchable
- **Standard Library** — math, integer, relational, geometric, texture, atomic, ray-tracing, imageblock, SIMD-group, quad-group functions
- **Metal 4 Features** — C++17 support, Tensors, Per-Vertex values, Metal Performance Primitives

## Original Document

Apple's official PDF:
<https://developer.apple.com/metal/Metal-Shading-Language-Specification.pdf>

## LLM / Context7 Usage

A [`context7.json`](context7.json) file is included for use with [Context7](https://context7.com) and similar tools that load documentation into LLM context.

## Notes

- Source: `Metal-Shading-Language-Specification.pdf` — Version 4, dated 2025-10-23.
- Some complex multi-column tables that cannot be reliably parsed are rendered as preformatted code blocks.
- Images and figures from the original PDF are not included (text-only conversion).
- The [`convert_pdf.py`](convert_pdf.py) script used for conversion is included for reproducibility.
