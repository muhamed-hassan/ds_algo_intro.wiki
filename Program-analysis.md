![Program Analysis](https://github.com/muhamed-hassan/ds_algo_intro/assets/17825804/26150af4-662f-4b6d-9c3d-22de5d843315)

A basic way of thinking to write simple small programs, then this way will grow up in complexity later. Always get your head around what you do to achieve the required task on hand as it should.

[SRP](https://en.wikipedia.org/wiki/Single-responsibility_principle) and [separation of concerns](https://en.wikipedia.org/wiki/Separation_of_concerns) methodologies are used during coding those [examples](https://github.com/muhamed-hassan/ds_algo_intro/blob/master/Basics/main.cpp) for better analysis and easy way of thinking to start writing clean code.

![image](https://github.com/muhamed-hassan/ds_algo_intro/assets/17825804/5bf3f11b-b7ef-4137-9abd-79e62c9bc430)

***
***

# Used algorithm (applied logical steps) to solve the given problem: 

### Applied logical steps on example 1:

* [1] Assuming the inputs are received from the user from `some sort of input-mechanism` to the computer as [the console](https://en.wikipedia.org/wiki/Console_application) for instance in our simple scenarios.

* [2] Processing the received inputs:
  - define a PI constant to be used later in our calculations 
  - compute the value of `area` based on that PI constant beside using the value of the received inputs
  - compute the value of `circumference` based on that PI constant beside using the value of the received inputs

* [3] Displaying the results after processing them properly to the user using some sort of `output-mechanism` that are attached to the computer
  - displaying the calculated value of `area`
  - displaying the calculated value of `circumference`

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
