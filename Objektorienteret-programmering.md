# Målpinde

1. Eleven kan anvende et objektorienteret programmeringssprog til at udarbejde konsolprogrammer, der indeholder flere klasser og er i overensstemmelse med OOP konceptet.

2. Eleven har en grundlæggende viden om det valgte programmeringssprog/framework.
```csharp
using System;

class Program
{
    static void Main(string[] args)
    {
        // Declare and initialize variables
        string greeting = "Hello, World!";
        int num1 = 5;
        int num2 = 3;

        // Display a greeting
        Console.WriteLine(greeting);

        // Perform arithmetic operations
        int sum = num1 + num2;
        int product = num1 * num2;

        // Display the results
        Console.WriteLine("Sum: " + sum);
        Console.WriteLine("Product: " + product);
    }
}
```

3. Eleven kan definere og designe egne klasser.
```csharp
using System;

class Person
{
    // Properties
    public string Name { get; set; }
    public int Age { get; set; }

    // Constructor
    public Person(string name, int age)
    {
        Name = name;
        Age = age;
    }

    // Method to introduce the person
    public void Introduce()
    {
        Console.WriteLine($"Hello, I am {Name}, and I am {Age} years old.");
    }
}

class Program
{
    static void Main(string[] args)
    {
        // Create an instance of the Person class
        Person person1 = new Person("Alice", 30);

        // Access properties and methods of the class
        Console.WriteLine($"Name: {person1.Name}");
        Console.WriteLine($"Age: {person1.Age}");
        person1.Introduce();
    }
}
```

4. Eleven kan erklære og instantiere objekter.
```csharp
using System;

class Person
{
    public string Name { get; set; }
    public int Age { get; set; }

    public Person(string name, int age)
    {
        Name = name;
        Age = age;
    }

    public void Introduce()
    {
        Console.WriteLine($"Hello, I am {Name}, and I am {Age} years old.");
    }
}

class Program
{
    static void Main(string[] args)
    {
        // Create instances of the Person class
        Person person1 = new Person("Alice", 30);
        Person person2 = new Person("Bob", 25);
        Person person3 = new Person("Charlie", 35);

        // Access properties and methods of the objects
        Console.WriteLine($"Name: {person1.Name}, Age: {person1.Age}");
        person1.Introduce();

        Console.WriteLine($"Name: {person2.Name}, Age: {person2.Age}");
        person2.Introduce();

        Console.WriteLine($"Name: {person3.Name}, Age: {person3.Age}");
        person3.Introduce();
    }
}
```
5. Eleven kan redegøre for typer af collections og kan udpege hensigtmæssigt i forhold til et behov.
 

6. Eleven kan anvende en given kodestandard for det pågældende sprog.

7. Eleven kan håndtere "exception handling".

8. Eleven kan redegøre for OOP konceptet såsom indkapsling, polymorfi og arv.

9. Eleven kan udarbejde en applikation som gør brug af OOP konceptet.

10. Eleven kan implementere abstrakte klasser og metoder.

11. Eleven kan skelne mellem override og overload af metoder.

12. Eleven kan skelne mellem valget af "access modifiers"/virkefelter.