<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>Красивый калькулятор</title>
<style>
    body {
        font-family: "Segoe UI", sans-serif;
        background: linear-gradient(135deg, #2c3e50, #4ca1af);
        height: 100vh;
        display: flex;
        align-items: center;
        justify-content: center;
        margin: 0;
    }

    .calculator {
        width: 300px;
        background: #1e1e1e;
        padding: 20px;
        border-radius: 20px;
        box-shadow: 0 10px 30px rgba(0,0,0,0.3);
    }

    .display {
        width: 100%;
        height: 60px;
        background: #000;
        color: #0f0;
        font-size: 32px;
        text-align: right;
        padding: 10px;
        border-radius: 10px;
        box-sizing: border-box;
        margin-bottom: 15px;
        overflow: hidden;
    }

    .buttons {
        border-radius:50%;
        
        display: grid;
        grid-template-columns: repeat(4, 1fr);
        grid-gap: 10px;
    }

    button {
        padding: 20px;
        font-size: 20px;
        border: none;
        border-radius: 12px;
        background: #333;
        color: #fff;
        cursor: pointer;
        transition: 0.2s;
    }

    button:active {
        transform: scale(0.95);
        background: #444;
    }

    .operator {
        background: #ff9500;
    }

    .operator:active {
        background: #e08900;
    }

    .equals {
        background: #34c759;
        grid-column: span 2;
    }

    .equals:active {
        background: #28a745;
    }

    .clear {
        background: #ff3b30;
    }

    .clear:active {
        background: #d72a20;
    }
</style>
</head>

<body>

<div class="calculator">
    <div class="display" id="display">0</div>

    <div class="buttons">
        <button class="clear" onclick="clearDisplay()">C</button>
        <button onclick="appendValue('(')">(</button>
        <button onclick="appendValue(')')">)</button>
        <button class="operator" onclick="appendValue('/')">÷</button>

        <button onclick="appendValue('7')">7</button>
        <button onclick="appendValue('8')">8</button>
        <button onclick="appendValue('9')">9</button>
        <button class="operator" onclick="appendValue('*')">×</button>

        <button onclick="appendValue('4')">4</button>
        <button onclick="appendValue('5')">5</button>
        <button onclick="appendValue('6')">6</button>
        <button class="operator" onclick="appendValue('-')">−</button>

        <button onclick="appendValue('1')">1</button>
        <button onclick="appendValue('2')">2</button>
        <button onclick="appendValue('3')">3</button>
        <button class="operator" onclick="appendValue('+')">+</button>

        <button onclick="appendValue('0')">0</button>
        <button onclick="appendValue('.')">.</button>
        <button class="equals" onclick="calculate()">=</button>
    </div>
</div>

<script>
    const display = document.getElementById("display");

    function appendValue(val) {
        if (display.innerText === "0") {
            display.innerText = val;
        } else {
            display.innerText += val;
        }
    }

    function clearDisplay() {
        display.innerText = "0";
    }

    function calculate() {
        try {
            display.innerText = eval(display.innerText);
        } catch {
            display.innerText = "Ошибка";
        }
    }
</script>

</body>
</html>
