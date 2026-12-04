# Ex.06 Design of a Standard Calculator
## Date: 03.12.2026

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
hme.html

<html>
<head>
    <title>Calculator</title>
    
    <script src="hme.js"></script>
    <link href="hme.css" rel="stylesheet">
</head>
<body>
    <h1>PRADEEP S 26015813</h1> 
    <div class="calculator">
        <input type="text" id="t1" disabled>
        <br><br>
        <button onclick="AC()">AC</button>
        <button onclick="AppendNumber('1')">1</button>
        <button onclick="AppendNumber('2')">2</button>
        <button onclick="AppendOperator('*')">X</button>
        <br><br>
        <button onclick="AppendNumber('3')">3</button>
        <button onclick="AppendNumber('4')">4</button>
        <button onclick="AppendNumber('5')">5</button>
        <button onclick="AppendOperator('/')">/</button>
        <br><br>
        <button onclick="AppendNumber('6')">6</button>
        <button onclick="AppendNumber('7')">7</button>
        <button onclick="AppendNumber('8')">8</button>
        <button onclick="AppendOperator('+')">+</button>
        <br><br>
        <button onclick="AppendNumber('9')">9</button>
        <button onclick="AppendNumber('0')">0</button>
        <button onclick="AppendOperator('-')">-</button>
        <button onclick="result()">=</button>
    </div>
</body>
</html>

hme.css

body
{
    margin: 0;
    height: 100vh;
    display: flex;
    flex-direction: column
    justify-content: center;
    align-items: center;
    background-color: rgb(0, 255, 255);;
}
.calculator
{
    border: solid yellow;
    border-width: 10px;
    border-radius: 25px;
    padding: 35px;
    width: 220px;
    text-align: center;
    background-color: red;
}
input
{
    width: 210px;
    height: 40px;
    font-size: 22px;
    text-align: right;
    border-radius: 8px;
    border: none;
    background-color: white;
}
button
{
    width: 45px;
    height: 40px;
    border-radius: 10px;
    background-color: rgb(128, 0, 122);
    color: rgb(255, 255, 255);
    border: none;
    font-size: 16px;
}
button:hover
{
    background-color: pink ;
}

hme.js

function AppendNumber(x)
{
    document.getElementById('t1').value+=x;
}
function AppendOperator(y)
{
    document.getElementById('t1').value+=y;
}
function AC()
{
    document.getElementById('t1').value="";
}
function result()
{
    var expr=document.getElementById('t1').value;
    document.getElementById('t1').value=eval(expr);
}
```

## OUTPUT:
![alt text](<pradeep/masapp/static/Screenshot 2026-12-04 145454.png>)
![alt text](<pradeep/masapp/static/Screenshot 2026-12-04 145505.png>)
## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
