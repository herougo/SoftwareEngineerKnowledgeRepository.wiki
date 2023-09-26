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

## Unsorted

- C# extension methods all you to add functions like i.GreaterThan(0);
- Keyboard shortcuts
  - extract method - highlight and Ctrl+R Ctrl+M (refactor method)
  - property - type "prop" then hit tab twice
    - also works for "ctor" and "dtor"
