# OOP and Java Basics

## Object-Oriented Programming

**Object-Oriented Programming (OOP)** is a programming style that organizes code around objects. Objects combine data with methods that work on that data.

## Java program entry point

```java
public static void main(String[] args)
```

The Java launcher looks for this method when starting a program.

- **`public`** — lets the Java launcher access the method.
- **`static`** — lets Java call the method without creating an object first.
- **`void`** — means the method returns no value.
- **`main`** — the method name Java recognizes as the entry point.
- **`String[]`** — an array of strings that can hold command-line arguments.
- **`args`** — the parameter name; it can be changed to another valid name.

## 1. Class

A **class** is a blueprint that describes what its objects contain and can do. It defines:

- **Fields** — data or properties.
- **Methods** — actions or behavior.

For example, a `DarkVerse` class can have fields such as `name` and `mafiaId`, and a method such as `mission()`.

## 2. Object

An **object** is an instance of a class created while a program runs. An object has:

- **State** — the values stored in its fields.
- **Behavior** — the actions it can perform through methods.
- **Identity** — what distinguishes it from other objects.

```java
DarkVerse mafia1 = new DarkVerse("Dante Maroni", 1001);
```

Here, `mafia1` refers to an object created from the `DarkVerse` class.

## 3. Constructor

A **constructor** initializes an object when it is created.

- Its name matches the class name.
- It has no return type, not even `void`.
- It runs when `new` creates an object.

### Parameterized constructor

A constructor with parameters lets the caller provide initial values:

```java
DarkVerse(String name, int mafiaId) {
    this.name = name;
    this.mafiaId = mafiaId;
}
```

### Creating an object

```java
DarkVerse mafia1 = new DarkVerse("Dante Maroni", 1001);
```

The constructor receives `"Dante Maroni"` and `1001` and assigns them to the new object's fields.

### Constructor types

- **No-argument constructor** — takes no parameters.
- **Parameterized constructor** — takes parameters.
- **Default constructor** — supplied by the compiler only when the class declares no constructor.

`new DarkVerse(...)` creates an object and calls its constructor. A constructor call normally appears as part of object creation; `new DarkVerse(...)` by itself creates an object without storing its reference in a variable.

## 4. The `this` keyword

`this` refers to the current object. It is commonly used to distinguish an object's field from a constructor or method parameter with the same name:

```java
this.name = name;
```

Here, `this.name` means the field belonging to the current object, while `name` means the constructor parameter.

Other uses of `this` include calling another constructor in the same class with `this(...)`, calling a method with `this.methodName()`, and passing or returning the current object. A `this(...)` constructor call must be the first statement in the constructor.

## 5. Encapsulation

**Encapsulation** keeps an object's data and the methods that work on that data together, while controlling access to the data.

A common approach is to:

1. Declare fields `private`.
2. Provide public getter and setter methods when outside code needs to read or update them.

```java
class Encapsulation {
    private int empId;

    public void setEmpId(int empId) {
        this.empId = empId;
    }

    public int getEmpId() {
        return empId;
    }
}
```

Usage:

```java
Encapsulation employee = new Encapsulation();
employee.setEmpId(199);
System.out.println(employee.getEmpId());
```

The field is private, so other classes use the public methods instead of accessing `empId` directly. A setter can also check whether a new value is valid before storing it.

## Example: Classes, Objects, Constructor, and Method

```java
package revision;

class Encapsulation {
    private int empId;

    public void setEmpId(int empId) {
        this.empId = empId;
    }

    public int getEmpId() {
        return empId;
    }
}

public class DarkVerse {
    String name;
    int mafiaId;

    DarkVerse(String name, int mafiaId) {
        this.name = name;
        this.mafiaId = mafiaId;
    }

    void mission() {
        System.out.println(name + " is on a mission");
    }

    public static void main(String[] args) {
        DarkVerse mafia1 = new DarkVerse("Dante Maroni", 1001);
        DarkVerse mafia2 = new DarkVerse("Tristan Caine", 9494);

        Encapsulation employee = new Encapsulation();
        employee.setEmpId(199);

        System.out.println("Encapsulation example: " + employee.getEmpId());

        mafia1.mission();
        mafia2.mission();
    }
}
```

Because `DarkVerse` is public, save this code in **`DarkVerse.java`** inside the `revision` package. The `Encapsulation` class is not public, so it can be declared in the same file.

### Example output

```text
Encapsulation example: 199
Dante Maroni is on a mission
Tristan Caine is on a mission
```

## Quick recap

| Concept | Meaning |
|---|---|
| Class | Blueprint that defines fields and methods |
| Object | Runtime instance of a class |
| Constructor | Initializes an object when it is created |
| `this` | Refers to the current object |
| Encapsulation | Controls access to an object's data |
| `main` | Standard entry point for launching a Java program |
