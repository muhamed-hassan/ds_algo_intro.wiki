![Program Analysis](https://github.com/muhamed-hassan/ds_algo_intro/assets/17825804/26150af4-662f-4b6d-9c3d-22de5d843315)

A basic way of thinking to write simple small programs, then this way will grow up in complexity later. Always get your head around what you do to achieve the required task on hand as it should.

[SRP](https://en.wikipedia.org/wiki/Single-responsibility_principle) and [separation of concerns](https://en.wikipedia.org/wiki/Separation_of_concerns) methodologies are used during coding those [examples](https://github.com/muhamed-hassan/ds_algo_intro/blob/master/Basics/main.cpp) for better analysis and easy way of thinking to start writing clean code.

![image](https://github.com/muhamed-hassan/ds_algo_intro/assets/17825804/5bf3f11b-b7ef-4137-9abd-79e62c9bc430)

***
***

# Used algorithm (applied logical steps) to solve the given problem: 

### Applied logical steps on example 1:

* [1] Assuming the inputs are received from the user from `some sort of input-mechanism` to the computer as [the console](https://en.wikipedia.org/wiki/Console_application) for instance in our simple scenarios
  - receive the value of `radius` as a positive [**decimal fraction number**](https://en.wikipedia.org/wiki/Decimal#Decimal_fractions)
    - radius is 5.5

* [2] Processing the received inputs:
  - define a PI constant to be used later in the calculations using a definition of a **decimal fraction number**
    - PI constant is 3.14159
  - compute the value of `area` based on that PI constant beside using the value of the received inputs that will be stored later in a variable that is defined as a **decimal fraction number**
    - mathematical formula of computing the `area` is `area = bi * radius * radius`
  - compute the value of `circumference` based on that PI constant beside using the value of the received inputs that will be stored later in a variable that is defined as a **decimal fraction number**
    - mathematical formula of computing the `circumference` is `circumference = 2 * bi * radius`

* [3] Displaying the results after processing them properly to the user using some sort of `output-mechanism` that are attached to the computer
  - displaying the calculated value of `area` as "area = computedValueOfArea"
  - displaying the calculated value of `circumference` as "circumference = computedValueOfCircumference"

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
  - receive the value of `miles` as a positive [**integer number**](https://en.wikipedia.org/wiki/Integer)
    - miles are 96

* [2] Processing the received inputs:
  - converting the miles into kilometers by applying this mathematical formula `kilometers = 1.6 * miles`

* [3] Displaying the results after processing them properly to the user using some sort of `output-mechanism` that are attached to the computer
  - displaying "recievedValueOfMiles miles is computedValueOfKilometers kilometers"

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
