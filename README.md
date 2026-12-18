# Ex.06 Design of a Standard Calculator
## Date:4/12/2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
```
html
<html>
<head>
    <title>Simple Calculator</title>
    <link rel="stylesheet" href="calculator.css">
    
</head>
<body>

    <div class="calculator">
        <h2>Calculator</h2>

        <input type="text" id="display"  readonly>

        <div class="buttons">
            <button onclick="clearDisplay()" >C</button>
            <button onclick="appendValue('/')">/</button>
            <button onclick="appendValue('*')">*</button>
            <button onclick="deleteLast()">DEL</button>

            <button onclick="appendValue('7')">7</button>
            <button onclick="appendValue('8')">8</button>
            <button onclick="appendValue('9')">9</button>
            <button onclick="appendValue('-')">-</button>

            <button onclick="appendValue('4')">4</button>
            <button onclick="appendValue('5')">5</button>
            <button onclick="appendValue('6')">6</button>
            <button onclick="appendValue('+')">+</button>

            <button onclick="appendValue('1')">1</button>
            <button onclick="appendValue('2')">2</button>
            <button onclick="appendValue('3')">3</button>
            <button onclick="calculate()">=</button>

            <button onclick="appendValue('0')">0</button>
            <button onclick="appendValue('.')">.</button>
        </div>
    </div>
    <script src="calculator.js"></script>
</body>
</html>
java
let display = document.getElementById("display");

function appendValue(value) {
    display.value += value;
}

function clearDisplay() {
    display.value = "";
}

function deleteLast() {
    display.value = display.value.slice(0, -1);
}

function calculate() {
    try {
        if (!/^[0-9+\-*/.() ]+$/.test(display.value)) {
            throw new Error("Invalid");
        }

        let result = Function(
            '"use strict"; return (' + display.value + ')'
        )();

        display.value = Number.isFinite(result)
            ? result : "Error";
    } catch {
        display.value = "Error";
    }
}
css
body {
    font-family: Arial;
    background-color: white;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}

.calculator {
    width: 250px;
    padding: 20px;
    border: 1px solid black;
    border-radius: 5px;
    text-align: center;
}

input {
    width: 95%;
    height: 40px;
    margin-bottom: 10px;
    font-size: 20px;
    text-align: right;
}

.buttons {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 5px;
}

button {
    height: 45px;
    font-size: 18px;
    cursor: pointer;
}
```
## OUTPUT:
<img width="1280" height="980" alt="calculator0007" src="https://github.com/user-attachments/assets/4bdd58c2-bf37-4513-ae53-5e67a8f869ed" />

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
