# SSCD — Duplicate Variable Detector

Detects duplicate variable declarations directly from real source code.

## How to Use

1. Open `index.html` in any browser (no server needed).
2. Select the language of your code (Java, C/C++, Python, JavaScript).
3. Paste your source code into the left panel.
4. Click **▶ Detect Duplicates** (or press Ctrl+Enter).
5. Review results in the right panel.

## Supported Languages

| Language      | Detection method                              |
|---------------|-----------------------------------------------|
| Java          | Type-based declarations (`int x`, `String s`) |
| C / C++       | Type-based declarations with qualifiers        |
| Python        | Assignment statements (`x = ...`)             |
| JavaScript    | `var`, `let`, `const` declarations            |

## What It Detects

- All variable declarations in the pasted code
- Duplicate variable names (flagged with line numbers)
- First occurrence vs. subsequent re-declarations
- Full symbol table showing every declared variable

## Output

- **Declaration Log** — every detected declaration with its line number and status
- **Symbol Table** — unique variables with occurrence count
- **Verdict** — pass/fail summary

## Notes

- Open `index.html` directly in a browser — no install or server required.
- Scope is not tracked across functions; same name in any scope is flagged.
- Comments and keywords are filtered out automatically.
