# ☕ Java OOP — Object-Oriented Programming

> [!abstract] 🎯 What is OOP? Object-Oriented Programming (OOP) organizes code using **classes and objects**.
> 
> Java has 4 main OOP principles:
> 
> - 🔒 Encapsulation
> - 🧬 Inheritance
> - 🎭 Polymorphism
> - 🎯 Abstraction

---

## 1. 🏗️ Classes & Objects

**Class** → Blueprint.  
**Object** → Instance of a class.

```java
class Car {
    String brand;
    int speed;

    void drive() {
        System.out.println("Driving...");
    }
}
```

Create an object:

```java
Car myCar = new Car();

myCar.brand = "BMW";
myCar.speed = 120;

myCar.drive();
```

💡 `new` creates an object in memory.

---

## 2. 🔧 Constructors

A constructor initializes an object.

- Same name as the class.
- No return type.
- Called automatically when using `new`.

```java
class Car {
    String brand;

    Car(String brand) {
        this.brand = brand;
    }
}
```

```java
Car car = new Car("BMW");
```

💡 `this` refers to the current object.

---

## 3. 🔒 Encapsulation

Protect data by making fields `private` and accessing them through methods.

```java
class Person {
    private String name;

    public void setName(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }
}
```

```java
Person p = new Person();

p.setName("Alex");
System.out.println(p.getName());
```

💡 `private` protects data. `public` allows access.

---

## 4. 🧬 Inheritance

A class can inherit properties and methods from another class.

Use `extends`.

```java
class Animal {
    void eat() {
        System.out.println("Eating...");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("Woof!");
    }
}
```

```java
Dog dog = new Dog();

dog.eat();  // Inherited
dog.bark(); // Own method
```

💡 `Dog` inherits from `Animal`.

---

## 5. 🎭 Polymorphism

One method, different behaviours.

**Method overriding:**

```java
class Animal {
    void makeSound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {
    @Override
    void makeSound() {
        System.out.println("Woof!");
    }
}

class Cat extends Animal {
    @Override
    void makeSound() {
        System.out.println("Meow!");
    }
}
```

```java
Animal a1 = new Dog();
Animal a2 = new Cat();

a1.makeSound(); // Woof!
a2.makeSound(); // Meow!
```

💡 Same method call, different results.

---

## 6. 🎯 Abstraction

Hide implementation details and show only essential functionality.

### Abstract class

```java
abstract class Animal {
    abstract void makeSound();

    void sleep() {
        System.out.println("Sleeping...");
    }
}
```

```java
class Dog extends Animal {
    @Override
    void makeSound() {
        System.out.println("Woof!");
    }
}
```

💡 Abstract classes cannot be instantiated directly.

### Interface

Defines a contract that classes must implement.

```java
interface Flyable {
    void fly();
}

class Bird implements Flyable {
    public void fly() {
        System.out.println("Flying...");
    }
}
```

💡 `implements` connects a class to an interface.

---

## 7. ⚡ Method Overloading

Same method name, different parameters.

```java
class Calculator {

    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }
}
```

💡 Overloading = Same name, different parameters.

---

## 8. 🔑 Access Modifiers

|Modifier|Accessibility|
|---|---|
|`public`|Everywhere|
|`private`|Same class|
|`protected`|Same package + subclasses|
|_(default)_|Same package|

---

## 9. 🧠 Important OOP Keywords

|Keyword|Purpose|
|---|---|
|`class`|Defines a class|
|`new`|Creates an object|
|`this`|Current object|
|`super`|Parent class|
|`extends`|Inherits a class|
|`implements`|Implements an interface|
|`static`|Belongs to the class|
|`final`|Prevents certain modifications|
|`abstract`|Defines incomplete behaviour|
|`instanceof`|Checks object type|

---

## 📌 OOP — Quick Summary

|Concept|Main Idea|
|---|---|
|🏗️ Class|Blueprint|
|📦 Object|Instance of a class|
|🔧 Constructor|Initializes objects|
|🔒 Encapsulation|Protects data|
|🧬 Inheritance|Reuses existing code|
|🎭 Polymorphism|Different behaviours|
|🎯 Abstraction|Hides implementation|
|⚡ Overloading|Same method, different parameters|
|🔄 Overriding|Redefines inherited behaviour|

---

> [!tip] 💡 Remember
> 
> - **Encapsulation** → Protect.
> - **Inheritance** → Reuse.
> - **Polymorphism** → Adapt.
> - **Abstraction** → Hide.
> 
> These are the four pillars of Java OOP.