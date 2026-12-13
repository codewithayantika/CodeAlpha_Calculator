# NexCal — Scientific Calculator

A responsive scientific calculator made with HTML5, CSS3 and vanilla JavaScript for the CodeAlpha Frontend Development Internship, Task 2.

## Features
- Addition, subtraction, multiplication, division and modulo
- Parentheses and order of operations
- Powers, square/cube roots and factorials
- Trigonometric and inverse trigonometric functions
- Logarithms (`log`, `ln`), absolute value and exponential
- Constants: pi, e and previous answer (`Ans`)
- DEG/RAD angle modes
- Memory: MR, M+, M− and MC
- Calculation history, keyboard input and light/dark theme
- Responsive layout for desktop, tablet and mobile

## Project files
```text
CodeAlpha_NexCal/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Run the project
1. Extract the ZIP or clone this repository.
2. Open the folder in Visual Studio Code.
3. Open `index.html` in a browser, or use the Live Server extension.

## Example expressions
- `sqrt(144)+5^2`
- `sin(30)+cos(60)` (DEG mode)
- `log(1000)+ln(e)`
- `5!/(3!*2!)`
- `(12+8)*3^2`
- `cbrt(216)+abs(-9)`

Functions use parentheses, for example `sqrt(81)` and `sin(30)`.

## Keyboard shortcuts
- `0–9`, `.`: enter numbers
- `+`, `-`, `*`, `/`: operators
- `^`: exponent
- `Enter` or `=`: calculate
- `Backspace`: delete
- `Escape`: clear

## Limitations
NexCal evaluates supported numerical expressions. It is not a computer algebra system: it does not perform symbolic proofs or automatically solve every equation. Results use JavaScript floating-point numbers, so very large or extremely high-precision calculations may be limited by browser number precision.

## Internship
- Organization: CodeAlpha
- Domain: Frontend Development
- Task: Task 2 — Build a Calculator
