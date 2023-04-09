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

### Activity

![Activity diagram](https://github.com/fpmi-tp2023/labrabota4gr14a-petrik33/blob/diagrams/diagrams/activities.png)

### Class

![Class diagram of a product](https://github.com/fpmi-tp2023/labrabota4gr14a-petrik33/blob/diagrams/diagrams/classes.png)

### Sequence

![Sequence diagram](https://github.com/fpmi-tp2023/labrabota4gr14a-petrik33/blob/diagrams/diagrams/sequences.png)

### Component

![Component diagram](https://github.com/fpmi-tp2023/labrabota4gr14a-petrik33/blob/diagrams/diagrams/components.png)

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



