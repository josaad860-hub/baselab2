# BaseLab – Number System Converter

CS101 – Introduction to Computer Systems · Group Project
Horus University – Faculty of Artificial Intelligence

![BaseLab screenshot](screenshot.png)

**BaseLab** converts numbers between **Decimal, Binary, Octal and Hexadecimal**
and shows the step-by-step solution. All conversions are written in **C++**
(`converter.cpp`) and compiled to **WebAssembly**, so the C++ code runs
directly inside the browser.

## Features

- Convert from any system to all the others at once
- Step-by-step solution:
  - Any base → Decimal (multiply each digit by its place value)
  - Decimal → any base (repeated division, read remainders bottom to top)
- Binary shown in groups of 4 bits
- Input checking: e.g. `2` is rejected in Binary, `G` is rejected in Hex
- Quick example buttons and copy buttons

## Project files

| File | What it is |
|---|---|
| `converter.cpp` | The C++ code used by the web page |
| `main.cpp` | Console (terminal) version of the same converter |
| `converter.wasm` | `converter.cpp` after compiling to WebAssembly |
| `index.html` | The web page (the compiled C++ is embedded inside it) |
| `template.html` | The page before the C++ is embedded |
| `build.sh` | Rebuilds `index.html` after changing `converter.cpp` |

## How it works

1. The user types a number and chooses its system.
2. JavaScript sends the characters to C++ (`addChar`).
3. C++ converts it to decimal (`toDecimal`), then to the other systems (`fromDecimal`).
4. The page reads the result and the division steps from C++ and displays them.

## Run it

- **Online:** open the GitHub Pages link.
- **On your computer:** double-click `index.html`.
- **Console version:** `g++ main.cpp -o converter` then `./converter`

## Rebuild after editing `converter.cpp`

Requires `clang` with WebAssembly support (Linux, macOS, or Git Bash on Windows):

```bash
bash build.sh
```
