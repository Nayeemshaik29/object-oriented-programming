<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img src=".github/assets/banner-dark.svg" width="100%" alt="OOP in Java: cards for a class, another class and an enum slide in.">
  </picture>
</p>

Practice code for the basics of object-oriented programming in Java: classes, objects, constructors, fields and methods, modelled on a small e-commerce domain.

![Java](https://img.shields.io/badge/Java-2F2518?logo=openjdk&logoColor=9CDB6B)
![Topic](https://img.shields.io/badge/topic-OOP_basics-2F2518?labelColor=2F2518&color=6BC5F8)

## The model

```mermaid
classDiagram
    class Customer {
        customerId
        name
        contactNumber
        active
        printCustomerDetails()
        updateCustomerAddress()
        deactivateAccount()
    }
    class Address {
        houseNo
        street
        city
        pincode
    }
    class Order {
        orderId
        totalAmount
        status
        paid
        updateOrderStatus()
        markAsPaid()
        printOrderSummary()
    }
    class Payment {
        paymentType
        paymentStatus
    }
    class Product
    Customer --> Address
    Payment --> PaymentType
    Payment --> PaymentStatus
```

`PaymentStatus` has `INITIATED`, `SUCCESS`, `FAILED` and `REFUNDED`. `PaymentType` has `CASH_ON_DELIVERY`, `CREDIT_CARD` and `ONLINE_UP` (the last looks like a typo for `ONLINE_UPI`).

## Run the demo

```bash
git clone https://github.com/Nayeemshaik29/object-oriented-programming.git
cd object-oriented-programming
javac -d out src/com/java/oop/*.java
java -cp out com.java.oop.Main
```

`Main` creates a customer with an address, prints the details, changes the address, deactivates the account and prints again:

```
----- CUSTOMER DETAILS -----
ID: 101
Name: Nayeem
Address: 12A, MG Road, Hyderabad - 50033401
...
After updates:
Address: 45B, Brigade Road, Bangalore - 56005641
```

## Planned topics

The earlier README listed a longer path. None of it is in the code yet:

- Inheritance (single, multilevel, hierarchical), polymorphism through overloading and overriding, abstract classes and interfaces
- Constructor chaining, `this` and `super`, upcasting and downcasting, `instanceof`, `final`, static members, immutable classes
- Interview questions and output-based puzzles

For inheritance see [Demo](https://github.com/Nayeemshaik29/Demo), and for patterns built on OOP see [Design_Patterns](https://github.com/Nayeemshaik29/Design_Patterns).

## Project structure

```
src/com/java/oop/
├── Main.java
├── Customer.java  Address.java  Product.java  Orders.java  Payment.java
└── PaymentStatus.java  PaymentType.java
```

## Author

**Shaik Nayeem Basha**, Associate Software Engineer.
[GitHub](https://github.com/Nayeemshaik29) · [LinkedIn](https://www.linkedin.com/in/nayeem-shaik29/)
