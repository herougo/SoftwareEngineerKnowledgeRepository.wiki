# C#

## Style Guide

https://google.github.io/styleguide/csharp-style.html

```C#
interface IAnimal {
    public void Eat();
}

class FlyingAnimal : IAnimal {
   private int _stomachContents;
   public string Mood;

   public void Eat() {
       _stomachContents += 1;
       int localVar = 0;
       Mood = "happy";
   }
}
```

## Keywords

- **virtual** - used for making sure the proper version of a method is called depending on the type (see example)
- **abstract** - used for classes and abstract methods (no implementation)
- **override** - used for overriding virtual and abstract methods
- **internal** - accessible only within files in the same assembly (e.g. dll)
- **partial** - used to split class contents across different sections/files
- **sealed** - classes cannot inherit this class (e.g. `sealed class SealedClass`)
- **read-only** - cannot be modified after the field is initialized at run-time (different from const)
- **ref** - like C++ reference (even setting the argument to something else changes what was passed into the function)
- **in** - used to state that a parameter cannot be modified by the method (i.e. overwritten parameter)
- **out** - used to state that a parameter MUST be modified by the method (useful for returning multiple values)

## virtual

```C#
class Animal {
   public void eat() {...}
}
class FlyingAnimal : Animal {
   public void eat() {...}
}

Animal a = new FlyingAnimal();
a.eat(); // calls Animal.eat (not FlyingAnimal.eat)

class AnimalV2 {
   public virtual void eat() {...}
}
class FlyingAnimalV2 : AnimalV2 {
   public virtual void eat() {...}
}

AnimalV2 a = new FlyingAnimalV2();
a.eat(); // calls FlyingAnimalV2.eat
```

## abstract / override Keywords

```C#
abstract class Shape
{
    public abstract int GetArea();
}

class Square : Shape
{
    private int _side;

    public Square(int n) => _side = n;

    // GetArea method is required to avoid a compile-time error.
    public override int GetArea() => _side * _side;
}
```

## partial

```C#
public partial class Employee
{
    public void DoWork()
    {
    }
}

public partial class Employee
{
    public void GoToLunch()
    {
    }
}
```

## interface

An **interface** is a completely "abstract class", which can only contain abstract methods and properties (with empty bodies):

```C#
// interface
interface IAnimal 
{
  void animalSound(); // interface method (does not have a body)
  void run(); // interface method (does not have a body)
}
```

## Extension Methods

They look like they're methods of the class, but they are defined elsewhere.

```C#
namespace ExtensionMethods
{
    public static class MyStringExtensions
    {
        public static int WordCount(this string str)
        {
            return str.Split(new char[] { ' ', '.', '?' },
                             StringSplitOptions.RemoveEmptyEntries).Length;
        }
    }
}

/*
string s = "Hello Extension Methods";
int i = s.WordCount();
*/
```

Notes:

- If we have `Class1 c = new SubClassOfClass1(); c.MyExtensionMethod();`, the Class1 implementation is used.

Source:

- https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods

## in, out, and ref

### ref

class ReferenceTypeExample
{
  static void Enroll(ref Student student)
  {
    // With ref, all three lines below alter the student variable outside the method.
    student.Enrolled = true;
    student = new Student();
    student.Enrolled = false;
  }
}


### in

```C#
class ReferenceTypeExample
{
  static void Enroll(in Student student)
  {
    // With in assigning a new object would throw an error
    // student = new Student();

    // We can still do this with reference types though
    student.Enrolled = true;
  }

  static void Main()
  {
    var student = new Student
    {
      Name = "Susan",
      Enrolled = false
    };

    Enroll(student);
  }
}
```

### out

```C#
class ReferenceTypeExample
{
  static void Enroll(out Student student)
  {
    //We need to initialize the variable in the method before we can do anything
    student = new Student();
    student.Enrolled = false;
  }

  static void Main()
  {
    Student student;

    Enroll(out student); // student will be equal to the value in Enroll. Name will be null and Enrolled will be false.
  }
}
```

Source:

- https://www.pluralsight.com/guides/csharp-in-out-ref-parameters

## Record

1) **Record** - basically classes (without methods) with built-in immutability, tostring, and equality
2) `record class` and `record` mean the same thing
3) **positional record type** (short form).

```C#
record CarRecord(string Make, string Model, string Color);
...
CarRecord car = new CarRecord("Ford", "First", "Blue");
string make = car.Make; // can access properties like this
```

4) Non-destructive mutation: `CarRecord ourOtherCar = myCarRecord with {Model = "Odyssey"};`
5) record structs vs records: One major difference between record structs and records is that a record struct is mutable by default. To make a record struct immutable, you must use add the readonly modifier (e.g. `public readonly record struct ReadOnlyPoint(double X, double Y, double Z);`).

## Unsorted

- C# extension methods all you to add functions like i.GreaterThan(0);
- Keyboard shortcuts
  - extract method - highlight and Ctrl+R Ctrl+M (refactor method)
  - property - type "prop" then hit tab twice
    - also works for "ctor" and "dtor"
- Testing a console app
  - move logic into a class and test the class
  - source: https://stackoverflow.com/questions/43160873/how-to-unit-test-a-console-program-that-reads-input-and-writes-to-the-console
- "Mocking" a function that uses Console.ReadLine
  - put readline in its own class
  - write a subclass in the test (public class TestNameRetriever : ConsoleNameRetriever)
  - https://stackoverflow.com/questions/3161341/c-sharp-unit-test-for-a-method-which-calls-console-readline