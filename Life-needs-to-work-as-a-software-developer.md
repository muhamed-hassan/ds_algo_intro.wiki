![d7521wa-d325bd55-f30d-4f58-95c8-a951f6098098](https://github.com/user-attachments/assets/2d3efbdc-4ee6-4092-a089-f1ec045058a9)

# Life wisdom:

* Always teach yourself to re-use the abstraction AKA the easy interfaces of other complicated code to facilitate the development a bit.

* Do not invent the fucken wheel.

* Upon need check the existence of an abstraction that do a certain thing according to the task on hand in the language features or an existing library in the project you're working on as the development framework or others. Otherwise do a **tradeoff**: should i raise a request to the highest technical head in the room to bring an external library to the app OR can i code it myself with a good understanding on the theory behind the code AKA the mathematical topics behind it.

* Think about abstraction from external libraries as a black box who has a expected certain input and expected certain output to do the job.

### [Life example](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java)

I had to make a generic http-client that works with common http-verbs to fit certain use cases where you can plug-in that easy interface of http-client within android-application to communicate with the backend effectively or within a scheduled-job component in the backend. This result in centralized control and less code in the future for re-use as an abstracted http-client within a certain project.

***
***

The below are needed regardless of your development specialization on the level of professions in [**`software development companies`**](https://github.com/muhamed-hassan/specialized-software-development-company-java-backend).

# Available development specializations:
* Java backend development
* C# backend development
* JavaScript web-frontend development
* Java mobile-frontend development
* C++ hardware development

# Required data-structures:
* [lists](https://en.wikipedia.org/wiki/List_(abstract_data_type)), 
* [sets](https://en.wikipedia.org/wiki/Set_(abstract_data_type)), 
* [maps](https://en.wikipedia.org/wiki/Associative_array)

# Required operations on those data-structures in a generic manner before diving into details based on your use-case:
* add a new element
* update an existing element
* remove an existing element
* get an existing element

***

# Development work flow:

1. Receive the business requirements as a work item.
2. Start developing it ([work item](https://github.com/muhamed-hassan/safe_planet/wiki/PM-Ticket_Template_Example)) as a part of your [JD](https://en.wikipedia.org/wiki/Job_description).
3. Then testing it locally on your computer on a separate feature-branch.
4. Push the work on the remote git-server to start the pull-request procedures.

Check the [guideline of code review](https://github.com/muhamed-hassan/code_review_guideline/wiki).

***
***

![giphy](https://github.com/muhamed-hassan/ds_algo_intro/assets/17825804/8f627930-f003-4f55-b11c-f8d58e4a9f31)

