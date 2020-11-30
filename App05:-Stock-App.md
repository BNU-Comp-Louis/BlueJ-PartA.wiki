# App05: Product Stock Application (with console based UI)

## Description
This is the first BlueJ application that will offer a user interface so that the application can be run by a user without using the BlueJ Object Bench.  It is based on the Stock Manager which contained a list of products that were being stocked and sold.

This application uses the **StockManager** and **Product** classes from App04 and adds a user interface class **StockApp** and a **Program** class which can be used to run the application without having to create any objects first.

The **InputReader** class is there to assist simple user input in the terminal window sometimes referred to as the console or command window.

![Class Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/appo5-classes.jpg)

## Requirements
### Feature Stage 1 - User Output   
The application should be a standard Java Application with a **Program** class and a main() method which can be used without creating a Program object.
The main() method in the Program class should create a **StockApp** which can print out a simple heading with the name of the application and the author name (you).  It should look something like what is shown below   

![Program Heading](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/ProgramHeading.jpg)   
Most methods accesses by the user should include good, clear messages to the user (System.out.println), and any method should print out messages to the use that cover most of the simple mistakes a user could make.  Marks will be deducted for unclear or incomplete messages to the user.
### Features Stage 2 - User Menu
The first feature that is required by the user is to be offered a menu of choices.  The user will enter their choice as a word, and in the first instance the menu can just offer the following choices:-
1. **Add** a new Product to stock list
2. **Print** all the products in stock
3. **Quit** the application
### Features Stage 3 - Additional Features
Once the basic menu is working then extend the menu to offer the following additional features.  You may want to use the **StockDemo** class to add more products to the stock to make testing easier.
1. **Remove** a product from stock list
2. **Deliver** a quantity of product
3. **Sell** a quantity of product
4. **Print** all the products in stock
5. **Search** and print a list of products based on part of the product name
6. **Low Stock** print a list of products whose stock levels are low
7. **Re-Stock** Re-stock all the low stock items up to a set minimum level
8. **Quit** the application
## Program Design
### UML: Use Case Diagram
![UML: Use Case Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/UCD-App05.jpg)

### UML: Class Diagram (10 marks)

![UML: Class Diagram](https://github.com/BNU-Comp-Louis/BlueJ-PartA/blob/master/app05-stock/Class%20Diagram.jpg)   
## Testing

### Black Box Testing (10 marks)
*The student must complete the following black box tests.  The actual product and id can be changed*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Add Product | id = 115,<br/> Name = "iPhone XS Max" | Product added |   | N/A |
| 02 | Add Product | id = 116,<br/> Name = "NZXT Watercooler" | Product added |   | N/A |
| 03 | Add Product | id = 117,<br/> Name = "Corsair 16gb Ram DDR4" | Product added |   | N/A |
| 04 | Add Product | id = 118,<br/> Name = "Razer Mouse" | Product added |  | N/A |
| 05 | Add Product | id = 119,<br/> Name = "Benq Monitor" | Product added |   | N/A |
| 06 | Add Product<br/>(duplicate ID) | id = 100,<br/> name = "Sony Playstation" | Error Message |   | N/A  |
| 07 | Add Product<br/>(blank name) | id = 116,<br/> name = "" | Error Message | Need to add a method to preform this check  | |
| 08 | Remove Product | id = 100| Product removed |   | N/A |
| 09 | Remove Product<br/>(invalid ID) | id = 200| Error Message | Method works need to adjust the printline for user  | |
| 10 | Print All Products | Print Chosen | 12 products listed |  | N/A |
| 11 | Deliver Product | id = 111,<br/> amount = 5 | quantity = 5 |  | N/A |
| 12 | Deliver Product<br/>(-ve amount) | id = 102,<br/>amount = -5 | Error Message |   | N/A |
| 13 | Sell Product | id = 100,<br/> amount = 2 | quantity = 5 |  | N/A |   
| 14 | Sell Product<br/>(> stock) | id = 100,<br/> amount = 5 | quantity = 4 |   | N/A |   
| 15 | Sell Product<br/>(-ve quantity) | id = 100,<br/> quantity = -2 | Error Message |  | N/A |   
| 16 | Search Product | name = "Apple" | 3 Product Listed |   | N/A |
| 17 | Low Stock | amount = 2 | 10 Products Listed |   | N/A |

*The student must provide a link to a text file recording (or recordings) of this testing from a terminal window*   

[Tests 1 to 7.txt](https://github.com/BNU-Comp-Louis/BlueJ-PartA/blob/master/app05-stock/Tests%201%20to%207.txt)   
[Tests 8 to 17.txt](https://github.com/BNU-Comp-Louis/BlueJ-PartA/blob/master/app05-stock/Tests%208%20to%2017.txt)   

## Evaluation (10  Marks)
* Stock manager provide access to the Stock ArrayList