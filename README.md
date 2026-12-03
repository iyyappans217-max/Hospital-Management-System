# 🏦 ATM and Banking System

**Project:** ATM and Banking System  
**Software:** StarUML  
**Domain:** Banking and Financial Services  
**📚 Subject:** Software Engineering / UML Modeling <br>
**Diagram Type:** Unified Modeling Language (UML)

| Details | Information |
|---|---|
| Register Number | 212225230108 |
| Name | IYYAPPAN S |
| Date | 03-12-2026 |

---


## 📁 PROJECT STRUCTURE

```text
ATM-AND-BANKING-SYSTEM/
│
├── README.md
│
└── images/
    ├── use-case-diagram.png
    ├── class-diagram.png
    ├── communication-diagram.png
    ├── package-diagram.png
    ├── activity-diagram.png
    └── sequence-diagram.png
```
 
## 🎯 AIM

To design and model an ATM and Banking System using StarUML by creating various UML diagrams to represent the system's functionality, structure, interactions, and workflow.

---

## 📌 PROBLEM STATEMENT

Banks need to provide customers with fast, secure, and reliable access to basic banking services. Traditional banking methods for simple transactions often result in long queues and increased workload for bank employees.

To overcome these limitations, an automated ATM and Banking System is proposed. The system allows customers to access banking services 24/7 using their ATM cards and PINs.

### System Requirements

1. Secure customer authentication using ATM cards and PINs.
2. Cash withdrawal from bank accounts.
3. Account balance inquiry.
4. Mini-statement printing.
5. ATM PIN changing facility.
6. Real-time transaction processing through the core banking system.
7. Accurate account balance and transaction maintenance.
8. Simple and user-friendly interface.
9. Secure handling of invalid PINs and insufficient balance.
10. Continuous availability of basic banking services.

---

# 📊 UML DIAGRAMS

## 1. USE CASE DIAGRAM

A Use Case Diagram is a behavioural UML diagram that represents the interactions between users (actors) and the system. It describes the different functionalities provided by the system from the user's perspective.

### Main Components

- **Actor:** Represents the user interacting with the system.
- **Use Case:** Represents a specific functionality.
- **System Boundary:** Defines the scope of the system.
- **Association:** Represents the relationship between actors and use cases.

### Functionalities

- Authenticate Card and PIN
- Withdraw Cash
- Check Account Balance
- Print Mini Statement
- Change ATM PIN
- Deposit Funds (if supported)

### Output

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/ebf4cdb6-82d9-449d-b240-dfaa056beca1" />

---

## 2. CLASS DIAGRAM

A Class Diagram is a structural UML diagram that represents the static structure of a system. It describes the classes, their attributes, methods, and relationships.

### Main Classes

1. **Customer:** Stores customer details and allows interaction with the ATM.
2. **Account:** Maintains account number, balance, and account status.
3. **ATM:** Handles customer requests and ATM operations.
4. **Bank Server:** Validates PINs and processes banking transactions.
5. **Transaction:** Maintains transaction details such as transaction ID, date, and amount.
6. **Card:** Stores card information and verifies card validity.
7. **Receipt:** Generates transaction receipts.

### Output

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/0636f1dc-dca2-4318-88f5-82123e54b917" />


---

## 3. COMMUNICATION DIAGRAM

A Communication Diagram is an interaction UML diagram that represents how different objects communicate with each other through messages.

It focuses on the relationships and message exchanges between objects rather than the time sequence of interactions.

### Main Objects

- Customer
- ATM
- Bank Server
- Cash Dispenser
- Receipt Printer

### Working Process

1. Customer inserts the ATM card and enters the PIN.
2. ATM sends the card details and PIN to the bank server.
3. Bank server validates the customer credentials.
4. Customer selects the withdrawal option.
5. ATM sends the withdrawal request to the bank server.
6. Bank server verifies the account balance.
7. Cash dispenser provides the requested amount.
8. Receipt printer generates the transaction receipt.

### Output

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/15165221-7b95-4d53-b858-a15204b18a12" />


---

## 4. PACKAGE DIAGRAM

A Package Diagram is a structural UML diagram used to organize related classes and components into logical groups called packages.

It provides a clear representation of the system architecture and shows the dependencies between different packages.

### Main Packages

1. **Presentation Package:** Handles the ATM user interface and customer interactions.
2. **Authentication Package:** Manages ATM card validation and PIN verification.
3. **Banking Services Package:** Handles cash withdrawal, balance inquiry, mini statements, and PIN changes.
4. **Transaction Package:** Manages transaction processing and receipt generation.
5. **Data Access Package:** Communicates with the database and core banking system.

### Output
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/040e7092-2834-4608-8974-47bbb7156c95" />


---

## 5. ACTIVITY DIAGRAM

An Activity Diagram is a behavioural UML diagram that represents the workflow of a system or process. It describes the sequence of activities performed to complete a particular operation.

### Cash Withdrawal Workflow

1. Start the ATM system.
2. Insert the ATM card.
3. Enter the PIN.
4. Validate the card and PIN.
5. If the PIN is invalid, display an error message and eject the card.
6. If the PIN is valid, display the ATM menu.
7. Select the cash withdrawal option.
8. Enter the withdrawal amount.
9. Check the available account balance.
10. If sufficient balance is available, dispense cash and update the account balance.
11. Display the transaction confirmation.
12. Print the receipt.
13. Eject the ATM card.
14. End the process.

### Output

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/babb70e8-6d8a-43cc-9263-d3cc065e82b6" />


---

## 6. SEQUENCE DIAGRAM

A Sequence Diagram is an interaction UML diagram that represents the sequence of messages exchanged between objects over time.

It illustrates how different objects interact with each other to complete a particular operation.

### Main Participants

- Customer
- ATM
- Bank Server
- Account
- Cash Dispenser

### Working Process

1. Customer inserts the ATM card and enters the PIN.
2. ATM sends the card details and PIN to the bank server.
3. Bank server validates the PIN and account details.
4. Bank server retrieves the account balance.
5. Customer selects the cash withdrawal option.
6. Customer enters the withdrawal amount.
7. ATM sends the withdrawal request to the bank server.
8. Bank server verifies the available balance.
9. Account balance is updated after successful authorization.
10. Cash dispenser dispenses the requested amount.
11. ATM displays the transaction confirmation.
12. Receipt is printed, and the card is returned.

### Benefits

- Represents interactions between system objects.
- Explains the order of messages exchanged.
- Helps understand the workflow of complex operations.
- Documents the detailed functionality of the system.
- Helps developers understand communication between components.

### Output
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/4a4bcc2d-fd42-473c-bb1b-961474020db6" />


---

## ✅ RESULT

Thus, the ATM and Banking System was successfully designed and modeled using StarUML. The six UML diagrams, namely Use Case, Class, Communication, Package, Activity, and Sequence Diagrams, were created to represent the system's functionality, structure, and interactions.

---

---

