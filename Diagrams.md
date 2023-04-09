## Task

Реализовать согласно [варианту для задания 2](https://github.com/fpmi-tp2023/labrabota4gr14a-petrik33/blob/main/README.md#задание-2) следующие виды диаграмм:
  * диаграмма вариантов использования, включая пример текстового сценария для одного из вариантов использования
  * диаграмма деятельности
  * диаграмма классов
  * диаграмма последовательности
  * диаграмма компонентов

## Diagrams

### Use-case

![Use-case diagram of products console application](https://github.com/fpmi-tp2023/labrabota4gr14a-petrik33/blob/diagrams/diagrams/use-cases.png)

UML use case diagrams are a visual representation of the interactions between actors (users or external systems) and a system under development. They show the various ways in which actors use the system to achieve their goals or tasks. Each use case represents a specific function or task that the system must perform to meet the needs of its users or external systems. Use cases provide a way to document and communicate the functional requirements of a system in a clear and concise manner. Use case diagrams can also help to identify potential errors, oversights, or conflicts in a system's design before implementation. Overall, use case diagrams are an important tool for software developers to ensure that the system meets the needs of its users and stakeholders.

### Activity

![Activity diagram](https://github.com/fpmi-tp2023/labrabota4gr14a-petrik33/blob/diagrams/diagrams/activities.png)

UML activity diagrams are used to model the flow of activities and actions within a system or process. They represent a series of actions and decisions that occur within a system, showing the sequence of events, as well as the conditions and logic that govern them. Activity diagrams are a visual tool for modeling workflows, business processes, and software programs. They can help to identify potential bottlenecks, redundancies, or inefficiencies in a process or system, as well as opportunities for optimization. Activity diagrams are particularly useful for designing complex systems or processes that involve multiple actors, decisions, and actions. They can also be used to document and communicate the system's behavior to stakeholders, including developers, testers, and end-users. Overall, activity diagrams are an important tool for software developers and process designers to ensure that the system or process functions correctly and efficiently.

### Class

![Class diagram of a product](https://github.com/fpmi-tp2023/labrabota4gr14a-petrik33/blob/diagrams/diagrams/classes.png)

UML class diagrams are used to represent the structure and behavior of object-oriented systems. They show the classes, interfaces, associations, and relationships between them. Class diagrams provide a visual representation of the system's architecture, enabling developers to easily understand and navigate the system's components. They are used to model the entities within a system, their attributes, and their interactions. Class diagrams help to identify the classes needed for a system, as well as their attributes, methods, and relationships. They can also help to identify potential design issues, such as overcomplicated class hierarchies, or missing or redundant classes. Class diagrams are often used in conjunction with use case diagrams to model the functionality of a system. They are an essential tool for software developers to ensure that the system architecture is well-designed and scalable, and that the code is maintainable and easy to understand.

### Sequence

![Sequence diagram](https://github.com/fpmi-tp2023/labrabota4gr14a-petrik33/blob/diagrams/diagrams/sequences.png)

UML sequence diagrams are used to depict the interactions between objects or components in a system. They show how objects collaborate with each other and in what order. Sequence diagrams illustrate the flow of messages between objects and the order in which those messages occur. They can be used to model a single use case or a scenario in a use case, providing a visual representation of the steps that are taken by the objects involved in the use case. Sequence diagrams are typically drawn from the perspective of a single object, which is shown as a vertical lifeline down the center of the diagram. Messages are represented as arrows between objects, with the object receiving the message located at the bottom of the arrow and the object sending the message at the top. Sequence diagrams are useful for identifying potential problems in the system design, such as messages being sent in the wrong order, or objects not receiving the necessary information to perform their tasks. They are a powerful tool for developers to ensure that the system is designed in a way that is both efficient and effective.

### Component

![Component diagram](https://github.com/fpmi-tp2023/labrabota4gr14a-petrik33/blob/diagrams/diagrams/components.png)

UML component diagrams provide a way to visualize and describe the high-level architecture of a system or application. They focus on the components or building blocks of a system, which can be either software or hardware, and how they interact with each other to form a functioning system. Components can be thought of as modules or libraries that have well-defined interfaces and can be developed and maintained separately. Component diagrams can show the relationships between these components and how they communicate with each other through interfaces, ports, and connectors. They can also show how components are deployed on hardware nodes and how they interact with other systems or external interfaces. Component diagrams can be used in both the design and implementation phases of software development to help developers understand the structure of a system and plan the implementation of individual components.

## Use-case Scenarios

### 1. Purchase Order Processing

**Primary actor(s):** User

**Goal:** To create a new purchase order and update the inventory database.

**Preconditions:**
- User is authenticated and authorized to create a purchase order.
- User has access to the system.

**Main success scenario:**
1. User selects "Create Purchase Order" option from the system menu.
2. System presents a form for user to enter purchase order details such as product name, quantity, and delivery date.
3. User enters the purchase order details and submits the form.
4. System verifies that the product is available in the inventory database.
5. System calculates the total cost of the purchase order and displays it to the user.
6. User confirms the purchase order and submits it.
7. System updates the inventory database to reflect the purchase and generates a purchase order number.
8. System notifies the user of the purchase order number and estimated delivery date.

**Alternative scenarios:**
2a. If the product is not available in the inventory database:
  - System displays an error message and prompts the user to select another product or cancel the purchase order.
6a. If the user cancels the purchase order:
  - System cancels the purchase order and returns the user to the main menu.
6b. If the user enters invalid purchase order details:
  - System displays an error message and prompts the user to correct the errors.

**Postconditions:**
- The purchase order is saved in the system.
- The inventory database is updated to reflect the purchase.
- The user is notified of the purchase order number and estimated delivery date.



