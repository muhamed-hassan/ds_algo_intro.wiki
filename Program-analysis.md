Program analysis: **`INPUTS -> PROCESSING -> OUTPUTS`**

A basic way of thinking to write simple small programs, then this way will grow up in complexity later. Always get your head around what you do to achieve the required task on hand as it should.

[SRP](https://en.wikipedia.org/wiki/Single-responsibility_principle) and [separation of concerns](https://en.wikipedia.org/wiki/Separation_of_concerns) methodologies are used during coding the below examples for better analysis and easy way of thinking to start writing clean code later.

[Full contents of main.cpp](https://github.com/muhamed-hassan/ds_algo_intro/wiki/Full-contents-of-main.cpp)

```
int main() {

    // Start on the first lesson
    cout << "Hello world!" << endl;


    /** Move to here later and comment/uncomment one-function-call by one */
    //displayProgramOneAnalysis();
    //displayProgramTwoAnalysis();
    //displayProgramThreeAnalysis();
    //displayProgramFourAnalysis();
    //displayProgramFiveAnalysis();
    //displayProgramSixAnalysis();
    //displayProgramSevenAnalysis();
    //displayProgramEightAnalysis();

    return 0;
}
```

***
***

# Used algorithm (applied logical steps) to solve the given problem: 

### Applied logical steps on example 1:

* [1] Assuming the inputs are received from the user from `some sort of input-mechanism` to the computer as [the console](https://en.wikipedia.org/wiki/Console_application) for instance in our simple scenarios
  - receive the value of `radius` as a positive [**decimal fraction number**](https://en.wikipedia.org/wiki/Decimal#Decimal_fractions) that will be stored later in a variable that is defined as a [**decimal fraction number**](https://github.com/muhamed-hassan/ds_algo_intro/wiki/Fundamental-built%E2%80%90in-data-types)
    - radius is 5.5

* [2] Processing the received inputs:
  - define a PI constant to be used later in the calculations using a definition of a [**decimal fraction number**](https://github.com/muhamed-hassan/ds_algo_intro/wiki/Fundamental-built%E2%80%90in-data-types)
    - PI constant is 3.14159
  - compute the value of `area` based on that PI constant beside using the values of the received inputs, then store the computed value in a variable that is defined as a [**decimal fraction number**](https://github.com/muhamed-hassan/ds_algo_intro/wiki/Fundamental-built%E2%80%90in-data-types)
    - mathematical formula of computing the `area` is `area = bi * radius * radius`
  - compute the value of `circumference` based on that PI constant beside using the values of the received inputs, then store the computed value in a variable that is defined as a [**decimal fraction number**](https://github.com/muhamed-hassan/ds_algo_intro/wiki/Fundamental-built%E2%80%90in-data-types)
    - mathematical formula of computing the `circumference` is `circumference = 2 * bi * radius`

* [3] Displaying the results after processing them properly to the user using `some sort of output-mechanism` that are attached to the computer
  - display the calculated value of `area` as "area = computedValueOfArea"
  - display the calculated value of `circumference` as "circumference = computedValueOfCircumference"

```
void displayProgramOneAnalysis() {
    /*
    Problem definition:
    *******************
    Write a program that asks the user to enter the radius of a circle and then
    computes and displays the circle's area and circumference
    */

    // Inputs => assume it has been entered via the user
    float radius = 5.5;

    // Processing
    float bi = 3.14159;
    float area = bi * radius * radius;
    float circumference = 2 * bi * radius;

    // Outputs
    cout << "area = " << area << endl;
    cout << "circumference = " << circumference << endl;
}
```

***

### Applied logical steps on example 2:

* [1] Assuming the inputs are received from the user from `some sort of input-mechanism` to the computer as [the console](https://en.wikipedia.org/wiki/Console_application) for instance in our simple scenarios
  - receive the value of `miles` as a positive [**integer number**](https://en.wikipedia.org/wiki/Integer) that will be stored later in a variable that is defined as an [**integer number**](https://github.com/muhamed-hassan/ds_algo_intro/wiki/Fundamental-built%E2%80%90in-data-types)
    - miles are 96

* [2] Processing the received inputs:
  - convert the miles into kilometers by applying this mathematical formula `kilometers = 1.6 * miles`, then store the computed value in a variable that is defined as a [**decimal fraction number**](https://github.com/muhamed-hassan/ds_algo_intro/wiki/Fundamental-built%E2%80%90in-data-types)

* [3] Displaying the results after processing them properly to the user using `some sort of output-mechanism` that are attached to the computer
  - display "recievedValueOfMiles miles is computedValueOfKilometers kilometers"

```
void displayProgramTwoAnalysis() {
    /*
    Problem definition:
    *******************
    Write a program that reads a mile from the console, and converts it
    to kilometers, and displays the result
    */

    // Inputs => assume it has been entered via the user
    int miles = 96;

    // Processing
    float kilometers = 1.6 * miles;

    // Outputs
    cout << miles << " miles is " << kilometers << " kilometers" << endl;
}
```

***

### Applied logical steps on example 3:

* [1] Assuming the inputs are received from the user from `some sort of input-mechanism` to the computer as [the console](https://en.wikipedia.org/wiki/Console_application) for instance in our simple scenarios
  - receive the value of `balance` as a positive [**integer number**](https://en.wikipedia.org/wiki/Integer) that will be stored later in a variable that is defined as an [**integer number**](https://github.com/muhamed-hassan/ds_algo_intro/wiki/Fundamental-built%E2%80%90in-data-types)
    - balance is 1000
  - receive the value of `annualInterestRate` as a positive [**decimal fraction number**](https://en.wikipedia.org/wiki/Decimal#Decimal_fractions) that will be stored later in a variable that is defined as a [**decimal fraction number**](https://github.com/muhamed-hassan/ds_algo_intro/wiki/Fundamental-built%E2%80%90in-data-types)
    - annualInterestRate is 3.5

* [2] Processing the received inputs:
  - compute the value of `interest` based on the values of the received inputs, then store the computed value in a variable that is defined as a [**decimal fraction number**](https://github.com/muhamed-hassan/ds_algo_intro/wiki/Fundamental-built%E2%80%90in-data-types)
    - mathematical formula of computing the `interest` is `interest = balance * (annualInterestRate / 1200)`

* [3] Displaying the results after processing them properly to the user using `some sort of output-mechanism` that are attached to the computer
  - display "The interest is computedValueOfInterest"

```
void displayProgramThreeAnalysis() {
    /*
    Problem definition:
    *******************
    Write a program that reads the balance and the annual percentage interest rate
    and displays the interest for the next month.
    */

    // Inputs => assume they have been entered via the user
    int balance = 1000;
    float annualInterestRate = 3.5;

    // Processing
    float interest = balance * (annualInterestRate / 1200);

    // Outputs
    cout << "The interest is " << interest << endl;
}
```

***

The rest is left as a homework for practice purposes. Just follow the used pattern in the previous examples of analyzing the requirements of the application in order to write its corresponding program. No need to rush. 😇 💪 

![diaigv8-02395ef6-7529-4afa-9266-e9502c6f8699](https://github.com/user-attachments/assets/be38bf33-7581-4b1d-b996-71019d88cddd)

