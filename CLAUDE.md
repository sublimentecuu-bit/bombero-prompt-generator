# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A pair of standalone, single-file HTML apps that generate positive/negative prompt pairs for ComfyUI image generation, used to create marketing imagery for Bombero Sport (a sublimation sportswear brand in Chihuahua, México) and its sister brands. UI text is in Spanish; the generated prompts are in English.

- `BomberoPromptGenerator.html` — multi-brand version (Bombero Sport, Insert Coin, Awareness Brand). The brand selector drives a `brandData` map of garment/style phrases injected into templates.
- `BSportPromptGeneratorMony.html` — single-brand variant of the same app with the brand selector removed and Bombero's garment/style values hardcoded as constants.

## Development

There is no build system, package manager, linter, or test suite. Each HTML file is fully self-contained (inline CSS and vanilla JS, no external dependencies). To develop or verify a change, open the file directly in a browser — no server needed. The only runtime API that needs care is `navigator.clipboard` (copy buttons), which requires a secure context or localhost.

## Architecture

Both files share the same structure and most of their code — a change to shared behavior (prompt templates, chip logic, styles, color/design/sport option lists) usually needs to be applied to **both files** to keep them in sync.

Prompt assembly (`generate()`):
1. `typeData[type]` holds a positive/negative template pair per image type (`athlete`, `kids`, `flatlay`, `lifestyle`, `concept`).
2. Placeholders `{garment}`, `{sport}`, `{style}` are substituted from the brand data (or constants in the BSport file) and selected sport chips.
3. Selected colors and design elements are prepended, and the optional free-text "Detalles extra" input is appended.
4. Negative templates are static per type and deliberately exclude competitor brand names (adidas, nike), text/watermarks, and type-inappropriate content (e.g. adults in kids shots, people in flat lays).

Selection state lives in plain globals: single-select `brand`/`type` (via `selectBrand`/`selectType`) and multi-select arrays `colors`/`designs`/`sports` (via `toggleChip`, which enforces at least one selection). Chips carry their English prompt value in `data-v` attributes while displaying Spanish labels. Selecting the `kids` type auto-adds the `soccer field` sport chip.

## Conventions

- Keep everything inline in the HTML files — do not split out CSS/JS files or add dependencies.
- Chip option pattern: `<div class="chip" data-v="<english prompt value>" onclick="toggleChip(this,<array>,'<english prompt value>')"><Spanish label></div>`; color chips also include a `.dot` span with a CSS gradient preview.
- Prompt vocabulary is English (that's what the image models expect); all user-facing labels are Spanish.
- Accent color is `#D85A30` throughout.
