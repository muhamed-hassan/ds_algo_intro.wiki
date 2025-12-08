```
function launcher() {

    //console.log("Hello world");

    /** Move to here later and comment/uncomment one-function-call by one */
    //displayProgramOneAnalysis();
    //displayProgramTwoAnalysis();
    //displayProgramThreeAnalysis();
    //displayProgramFourAnalysis();
    //displayProgramFiveAnalysis();
    //displayProgramSixAnalysis();
    //displayProgramSevenAnalysis();
    //displayProgramEightAnalysis();
}

/**
 **************************************************************************
 Simple programs that follows the pattern of "Inputs-Processing-Outputs"
 in its way of solving as below
 */

function displayProgramOneAnalysis() {
    /*
    Problem definition:
    *******************
    Write a program that asks the user to enter the radius of a circle and then
    computes and displays the circle's area and circumference
    */

    // Inputs => assume it has been entered via the user
    var radius = 5.5;

    // Processing
    var bi = 3.14159;
    var area = bi * radius * radius;
    var circumference = 2 * bi * radius;

    // Outputs
    console.log("area = " + area);
    console.log("circumference = " + circumference);
}

function displayProgramTwoAnalysis() {
    /*
    Problem definition:
    *******************
    Write a program that reads a mile from the console, and converts it
    to kilometers, and displays the result
    */

    // Inputs => assume it has been entered via the user
    var miles = 96;

    // Processing
    var kilometers = 1.6 * miles;

    // Outputs
    console.log(miles + " miles is " + kilometers + " kilometers");
}

function displayProgramThreeAnalysis() {
    /*
    Problem definition:
    *******************
    Write a program that reads the balance and the annual percentage interest rate
    and displays the interest for the next month.
    */

    // Inputs => assume they have been entered via the user
    var balance = 1000;
    var annualInterestRate = 3.5;

    // Processing
    var interest = balance * (annualInterestRate / 1200);

    // Outputs
    console.log("The interest is " + interest);
}

function displayProgramFourAnalysis() {
    /*
    Problem definition:
    *******************
    Write a program to print your income after taxes, assuming:
    Gross salary $78,000
    Social security tax 7.5% on the first $58,000 of income
    Federal tax is $3,000 PLUS 28% of all income over $30,000
    State tax is 10% of gross salary
    */

    // Inputs => assume it has been entered via the user
    var grossSalary = 78000;

    // Processing
    var socialSecurityTax;
    if (grossSalary >= 58000) {
        socialSecurityTax = 58000 * 0.075;
    } else {
        socialSecurityTax = 0;
    }
    var federalTax = 3000 + 0.28 * (grossSalary - 30000);
    var stateTax = grossSalary * 0.1;
    var netSalary = grossSalary - (socialSecurityTax + federalTax + stateTax);

    // Outputs
    console.log("Your net salary is " + netSalary);
}

function displayProgramFiveAnalysis() {
    /*
    Problem definition:
    *******************
    Write a program to print:
    Grade A for exam percentage greater than or equal 90,
    Grade B for scores in the range of 80 to 89,
    Grade C for scores in the range of 70 to 79,
    Grade D for scores in the range of 60 to 69,
    Grade F for all other grades
    */

    // Inputs => assume it has been entered via the user
    var score = 75;

    // Processing
    var grade;
    if (score >= 90) {
        grade = 'A';
    } else if (score < 89 && score >= 80) {
        grade = 'B';
    } else if (score < 79 && score >= 70) {
        grade = 'C';
    } else if (score < 69 && score >= 60) {
        grade = 'D';
    } else {
        grade = 'F';
    }

    // Outputs
    console.log("Your grade is " + grade);
}

function displayProgramSixAnalysis() {
    /*
    Problem definition:
    *******************
    Write a program to simulate a simple calculator
    */

    // Inputs => assume they have been entered via the user
    var firstOperand = 5.5;
    var secondOperand = 2.8;
    var mathOperator = '+';

    // Processing
    var result;
    var divisionByZeroError = false;
    var undefinedMathOperatorError = false;
    switch (mathOperator) {
        case '+':
            result = firstOperand + secondOperand;
            break;
        case '-':
            result = firstOperand - secondOperand;
            break;
        case '*':
            result = firstOperand * secondOperand;
            break;
        case '/':
            if (secondOperand == 0) {
                divisionByZeroError = true;
            } else {
                result = firstOperand / secondOperand;
            }
            break;
        default:
            undefinedMathOperatorError = true;
    }

    // Outputs
    if (divisionByZeroError) {
        console.log("Division be zero is not allowed");
    } else if (undefinedMathOperatorError) {
        console.log("Undefined math operator where it should be one of +, -, /, or *");
    } else {
        console.log("Result is " + result);
    }
}

function displayProgramSevenAnalysis() {
    /*
    Problem definition:
    *******************
    Find the sum of all the elements in an array
    */

    // Inputs => assume they have been entered via the user
    var dataSize = 10;
    var data = new Array( 1, 5, 10, 2, 3, 7, 6, 4, 8, 9 );

    // Processing
    var sum = 0;
    for (var cursor = 0; cursor < dataSize; cursor++) {
        sum += data[cursor];
    }

    // Outputs
    console.log("Sum is " + sum);
}

function displayProgramEightAnalysis() {
    /*
    Problem definition:
    *******************
    Check if a value do exist in an array or not
    */

    // Inputs => assume they have been entered via the user
    var valueToBeSearched = 3;
    var dataSize = 10;
    var data = new Array( 1, 5, 10, 2, 3, 7, 6, 4, 8, 9 );

    // Processing
    var valueToBeSearchedExisted = false;
    for (var cursor = 0; cursor < dataSize; cursor++) {
        if (data[cursor] == valueToBeSearched) {
            valueToBeSearchedExisted = true;
            break;
        }
    }

    // Outputs
    if (valueToBeSearchedExisted) {
        console.log(valueToBeSearched + " do exist ");
    } else {
        console.log(valueToBeSearched + " do not exist ");
    }
}
```