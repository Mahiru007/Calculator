function getNumbers() {
    let num1 = parseFloat(document.getElementById("input1").value);
    let num2 = parseFloat(document.getElementById("input2").value);

    if (isNaN(num1) || isNaN(num2)) {
        document.getElementById("resultDisplay").innerHTML = "Please enter valid numbers.";
        return null;
    }
    return { num1, num2 };
}

function add() {
    let numbers = getNumbers();
    if (numbers) {
        document.getElementById("resultDisplay").innerHTML =
            "Result: " + (numbers.num1 + numbers.num2);
    }
}

function subtract() {
    let numbers = getNumbers();
    if (numbers) {
        document.getElementById("resultDisplay").innerHTML =
            "Result: " + (numbers.num1 - numbers.num2);
    }
}

function multiply() {
    let numbers = getNumbers();
    if (numbers) {
        document.getElementById("resultDisplay").innerHTML =
            "Result: " + (numbers.num1 * numbers.num2);
    }
}

function divide() {
    let numbers = getNumbers();
    if (numbers) {
        if (numbers.num2 === 0) {
            document.getElementById("resultDisplay").innerHTML =
                "Error: Division by zero is not allowed.";
        } else {
            document.getElementById("resultDisplay").innerHTML =
                "Result: " + (numbers.num1 / numbers.num2);
        }
    }
}

function clearCalculator() {
    document.getElementById("input1").value = "";
    document.getElementById("input2").value = "";
    document.getElementById("resultDisplay").innerHTML = "Result will appear here";
}
