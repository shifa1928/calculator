# Ex.No:06 JavaScript Calculator
## Date: 2-12-2026
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM

```


<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Calculator</title>

    <style>
        body {
            background-color: #f4f4f8;
            font-family: Arial;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }

        .calculator {
            background-color: #222;
            padding: 14px;
            border-radius: 12px;
            width: 190px;
            box-shadow: 0 5px 15px #999;
        }

        #display {
            width: 100%;
            height: 38px;
            box-sizing: border-box;
            margin-bottom: 10px;
            text-align: right;
            font-size: 18px;
            padding: 8px;
            border: none;
            border-radius: 4px;
            background: #e9ecef;
        }

        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 7px;
        }

        button {
            height: 38px;
            border: none;
            border-radius: 4px;
            background: #444;
            color: white;
            font-size: 15px;
            cursor: pointer;
        }

        button:hover {
            opacity: 0.8;
        }

        .clear {
            background: #df514e;
            grid-column: span 2;
        }

        .operator {
            background: #ff9800;
        }

        .equal {
            background: #28a745;
            grid-column: span 2;
        }

    </style>
</head>

<body>

    <div class="calculator">

        <input type="text" id="display" value="" readonly>

        <div class="buttons">

            <button class="clear" onclick="clearDisplay()">C</button>
            <button class="operator" onclick="addValue('/')">/</button>
            <button class="operator" onclick="addValue('*')">*</button>

            <button onclick="addValue('7')">7</button>
            <button onclick="addValue('8')">8</button>
            <button onclick="addValue('9')">9</button>
            <button class="operator" onclick="addValue('-')">-</button>

            <button onclick="addValue('4')">4</button>
            <button onclick="addValue('5')">5</button>
            <button onclick="addValue('6')">6</button>
            <button class="operator" onclick="addValue('+')">+</button>

            <button onclick="addValue('1')">1</button>
            <button onclick="addValue('2')">2</button>
            <button onclick="addValue('3')">3</button>
            <button onclick="addValue('.')">.</button>

            <button onclick="addValue('0')">0</button>
            <button class="equal" onclick="calculate()">=</button>

        </div>

    </div>

    <script>

        function addValue(value) {
            document.getElementById("display").value += value;
        }

        function clearDisplay() {
            document.getElementById("display").value = "";
        }

        function calculate() {

            let display = document.getElementById("display");

            try {
                if (!/^[0-9+\-*/.()\s]+$/.test(display.value)) {
                    throw new Error("Invalid");
                }

                let result = Function(
                    '"use strict"; return (' + display.value + ')'
                )();

                if (!Number.isFinite(result)) {
                    throw new Error("Invalid");
                }

                display.value = result;

            } catch {
                display.value = "Error";
            }
        }

    </script>

</body>
</html>


```


## OUTPUT

<img width="1199" height="1312" alt="image" src="https://github.com/user-attachments/assets/46ec525c-8993-4ae1-b2ef-9e5c236588df" />


## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
