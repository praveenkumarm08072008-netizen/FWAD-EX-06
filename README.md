# EX-6 Design of a Standard Calculator

## AIM:

To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS to create attractive colors.

### Step 4:
Write a JavaScript program to implement five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
```html
#index.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calculator</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<main class="calculator" aria-label="Calculator">

    <div class="screen" aria-live="polite">
        <div class="expression" id="expression"></div>
        <div class="result" id="result">0</div>
    </div>

    <div class="keys">
        <button class="key clear" data-action="clear">C</button>
        <button class="key clear" data-action="delete">DEL</button>
        <button class="key op" data-op="÷">÷</button>
        <button class="key op" data-op="×">×</button>

        <button class="key" data-num="7">7</button>
        <button class="key" data-num="8">8</button>
        <button class="key" data-num="9">9</button>
        <button class="key op" data-op="−">−</button>

        <button class="key" data-num="4">4</button>
        <button class="key" data-num="5">5</button>
        <button class="key" data-num="6">6</button>
        <button class="key op" data-op="+">+</button>

        <button class="key" data-num="1">1</button>
        <button class="key" data-num="2">2</button>
        <button class="key" data-num="3">3</button>
        <button class="key equals" data-action="equals">=</button>

        <button class="key zero" data-num="0">0</button>
        <button class="key" data-num=".">.</button>
    </div>

</main>

<script src="script.js"></script>
</body>
</html>
```
```css
#style.css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:root {
    --desk: #d9dde0;
    --body: #2b3036;
    --lcd: #c7d3b0;
    --lcd-ink: #1f2a17;
    --key: #eceff1;
    --key-ink: #22272b;
    --op: #e0a030;
    --clear: #b5483a;
    --equals: #2f7f78;
}

body {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 16px;
    background: var(--desk);
    font-family: "Trebuchet MS", Arial, sans-serif;
}

.calculator {
    width: 100%;
    max-width: 340px;
    padding: 18px;
    background: var(--body);
    border-radius: 22px;
    box-shadow: 0 18px 30px rgba(0, 0, 0, 0.25);
}

/* Screen */
.screen {
    background: var(--lcd);
    color: var(--lcd-ink);
    border-radius: 10px;
    padding: 12px 14px;
    margin-bottom: 18px;
    min-height: 96px;
    display: flex;
    flex-direction: column;
    justify-content: flex-end;
    text-align: right;
    overflow: hidden;
    box-shadow: inset 0 3px 6px rgba(0, 0, 0, 0.25);
    font-family: "Courier New", monospace;
}

.expression {
    min-height: 22px;
    font-size: 16px;
    opacity: 0.65;
    word-break: break-all;
}

.result {
    font-size: 38px;
    font-weight: bold;
    line-height: 1.2;
    word-break: break-all;
}

.result.long {
    font-size: 24px;
}

.result.error {
    font-size: 18px;
    color: #8a1f12;
}

/* Keys */
.keys {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
}

.key {
    height: 58px;
    border: none;
    border-radius: 12px;
    background: var(--key);
    color: var(--key-ink);
    font-size: 22px;
    font-family: inherit;
    cursor: pointer;
    box-shadow: 0 4px 0 #9aa3a9;
    transition: transform 0.08s, box-shadow 0.08s;
}

.key:active {
    transform: translateY(3px);
    box-shadow: 0 1px 0 #9aa3a9;
}

.key:focus-visible {
    outline: 3px solid #ffffff;
    outline-offset: 2px;
}

.key.op {
    background: var(--op);
    box-shadow: 0 4px 0 #a8731a;
}

.key.clear {
    background: var(--clear);
    color: #fff;
    font-size: 18px;
    box-shadow: 0 4px 0 #7d2e24;
}

.key.equals {
    grid-row: span 2;
    height: auto;
    background: var(--equals);
    color: #fff;
    font-size: 30px;
    box-shadow: 0 4px 0 #1d514c;
}

.key.zero {
    grid-column: span 2;
}

.key.op:active { box-shadow: 0 1px 0 #a8731a; }
.key.clear:active { box-shadow: 0 1px 0 #7d2e24; }
.key.equals:active { box-shadow: 0 1px 0 #1d514c; }

/* Mobile */
@media screen and (max-width: 360px) {
    .calculator { padding: 12px; }
    .key { height: 52px; font-size: 20px; }
    .result { font-size: 30px; }
}
```
```javascript
#script.js
const expressionEl = document.getElementById("expression");
const resultEl = document.getElementById("result");
let expr = "";
let done = false;

function showInput() {
    expressionEl.textContent = "";
    resultEl.textContent = expr || "0";
    resultEl.classList.remove("error");
}

function calculate() {
    if (!expr) return;
    expressionEl.textContent = expr;
    try {
        const math = expr
            .replace(/×/g, "*")
            .replace(/÷/g, "/")
            .replace(/−/g, "-")
            .replace(/(?<![\d.])0+(?=\d)/g, ""); // remove leading zeros
        const value = Function("return " + math)();
        if (!isFinite(value)) throw new Error("Cannot divide by zero");
        expr = String(parseFloat(value.toPrecision(12)));
        resultEl.textContent = expr;
        resultEl.classList.remove("error");
        done = true;
    } catch (e) {
        resultEl.textContent = e.message === "Cannot divide by zero" ? e.message : "Invalid input";
        resultEl.classList.add("error");
        expr = "";
        done = false;
    }
}

document.querySelectorAll(".key").forEach((btn) => {
    btn.addEventListener("click", () => {
        const { num, op, action } = btn.dataset;

        if (num !== undefined) {
            if (done) { expr = ""; done = false; }
            expr += num;
        } else if (op) {
            done = false;
            expr += op;
        } else if (action === "clear") {
            expr = "";
            done = false;
        } else if (action === "delete") {
            expr = done ? "" : expr.slice(0, -1);
            done = false;
        } else if (action === "equals") {
            calculate();
            return;
        }
        showInput();
    });
});
```

### OUTPUT:

<img width="1831" height="983" alt="Screenshot 2026-12-17 155605" src="https://github.com/user-attachments/assets/033f37ee-a123-491b-85f7-8c4cfee64d74" />

<img width="1500" height="952" alt="Screenshot 2026-12-17 155706" src="https://github.com/user-attachments/assets/dd1b075c-66bc-4396-9be7-2885a6fb4b2d" />


## RESULT:
The program for designing a standard calculator using HTML, CSS, and JavaScript is executed successfully.
