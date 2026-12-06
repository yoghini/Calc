# Ex.06 Design of a Standard Calculator
## Date:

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
html
<!DOCTYPE html>
<html>
<head>
    <title>Standard Calculator</title>

    <link rel="stylesheet"
    href="{% static 'css/style.css' %}">
</head>

<body>

    <div class="calculator">

        <h1>Standard Calculator</h1>

        <input type="number" id="num1"
        placeholder="Enter first number">

        <input type="number" id="num2"
        placeholder="Enter second number">

        <div class="buttons">

            <button onclick="calculate('+')">Addition (+)</button>

            <button onclick="calculate('-')">Subtraction (-)</button>

            <button onclick="calculate('*')">Multiplication (*)</button>

            <button onclick="calculate('/')">Division (/)</button>

            <button onclick="calculate('%')">Modulus (%)</button>

        </div>

        <h2 id="result">Result: </h2>

        <button class="clear" onclick="clearCalculator()">
            Clear
        </button>

    </div>

    <script src="{% static 'js/script.js' %}"></script>

</body>
</html> 

css

body {
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #667eea, #764ba2);
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
}

.calculator {
    background: white;
    padding: 30px;
    border-radius: 15px;
    width: 350px;
    text-align: center;
    box-shadow: 0 5px 20px rgba(0,0,0,0.3);
}

h1 {
    color: #663399;
}

input {
    width: 90%;
    padding: 12px;
    margin: 10px 0;
    border: 1px solid #aaa;
    border-radius: 8px;
    font-size: 16px;
}

.buttons button {
    width: 100%;
    padding: 12px;
    margin: 6px 0;
    background: #667eea;
    color: white;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-size: 15px;
}

.buttons button:hover {
    background: #764ba2;
}

#result {
    color: green;
    margin-top: 20px;
}

.clear {
    background: #e74c3c;
    color: white;
    padding: 10px 25px;
    border: none;
    border-radius: 8px;
    cursor: pointer;
} 

javascript

function calculate(operator) {

    let num1 = parseFloat(document.getElementById("num1").value);
    let num2 = parseFloat(document.getElementById("num2").value);

    let result;

    if (isNaN(num1) || isNaN(num2)) {
        alert("Please enter both numbers");
        return;
    }

    switch (operator) {

        case '+':
            result = num1 + num2;
            break;

        case '-':
            result = num1 - num2;
            break;

        case '*':
            result = num1 * num2;
            break;

        case '/':
            if (num2 === 0) {
                alert("Cannot divide by zero");
                return;
            }
            result = num1 / num2;
            break;

        case '%':
            if (num2 === 0) {
                alert("Cannot divide by zero");
                return;
            }
            result = num1 % num2;
            break;
    }

    document.getElementById("result").innerHTML =
        "Result: " + result;
}

function clearCalculator() {

    document.getElementById("num1").value = "";

    document.getElementById("num2").value = "";

    document.getElementById("result").innerHTML = "Result: ";
} 

## OUTPUT:

<img width="1902" height="1017" alt="image" src="https://github.com/user-attachments/assets/eed012da-1993-4a3d-a3fe-5b072408c703" />


## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
