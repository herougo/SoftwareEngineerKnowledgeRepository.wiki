## C#

- C# extension methods all you to add functions like i.GreaterThan(0);
- Keyboard shortcuts
  - extract method - highlight and Ctrl+R Ctrl+M (refactor method)
  - property - type "prop" then hit tab twice
    - also works for "ctor" and "dtor"

## Python - Asyncio

- mixing asyncio with decorators: https://stackoverflow.com/questions/42043226/using-a-coroutine-as-decorator

```python
def foo(f):
    async def wrapper(*args, **kwargs):
        return await f(*args, **kwargs)
    return wrapper

@foo
async def boo(*args, **kwargs):
    pass
```

- Quart: https://medium.com/snaptravel/how-we-optimized-service-performance-using-the-python-quart-asgi-framework-and-reduced-costs-by-1362dc365a0

  - Personal notes: CPU context switching: CPU saves the thread state and does something else.

## Python - General

- this works
```python
class A:
    a = 'hello'
    b = a
assert A().b == 'hello'
```

## Python - SQLAlchemy

- there are 2 options for having your code interact with databases:
  - Gateway classes which act as the interface code and SQL queries (results in lots of code)
  - Object-Relational Mapping (ORM) use an OO paradigm for DB data manipulation (e.g. SQLAlchemy)
- this works

```python
class Parent(Base):  # Booking
    __tablename__ = "parent"
    id = Column(Integer, primary_key=True)
    child_id = Column(Integer, ForeignKey("child.id"), nullable=True)

class Child(Base):  # BookingPatchEvent
    __tablename__ = "child"
    id = Column(Integer, primary_key=True)
    parent_id = Column(Integer, ForeignKey("parent.id"))
    parent = relationship(Parent, uselist=False, foreign_keys=[parent_id])
```

- questions:
  - When you define a relationship, what happens behind the scenes when you access that attribute?
  - What if you overwrite the attribute with something else?

## Python - Metaclasses

Source: (optional) https://www.youtube.com/watch?v=NAQEj-c2CI8

- type of a class is "type" (e.g. type(MyClass))
  - "type" is the metaclass
- this creates a class
```python
MyClass = type('MyClass', (BaseClass,), {'attr1': 0, 'method1': my_method})
```
- this ...
```python
class Meta(type):
    def __new__(cls, class_name, bases, attrs):
        # called when the class itself is created (not instances of the class)
        print(attrs)
        result = super().__new__(cls, class_name, bases, attrs)
        return result

class Dog(metaclass=Meta):
    x = 5
    def hello(self):
        print('hi')

# attributes (x and hello) are printed without needing to create a Dog object
```

## Job Hunting

- aspects of a good portfolio project (https://www.youtube.com/watch?v=oC483DTjRXU)
  - design pattern, clean UI, CRUD functionality, authentication and authorization, database, solve a business problem

## Other

### Repository Design Pattern (and Gateways)

(not to be confused with a code repository)

Sources:

- https://softwareengineering.stackexchange.com/questions/300906/what-data-type-should-gateway-return-in-repository-pattern-to-eliminate-refactor
- http://code.tutsplus.com/tutorials/the-repository-design-pattern--net-35804

We have three main concerns that need their own classes:

- The "Repository," which takes and returns Domain Models.
- The "Gateway," which takes data from the Domain Model and returns some sort of generic data
- The "Factory," which takes the "generic" data from the Gateway and maps it to the Domain Model

A Repository needs two objects in order to do its job:

A "Gateway" for interacting with persistent storage
A "Factory" to translate data from the Gateway into the Domain Model

Code example:

```C#
public interface IBlogGateway
{
    // Returns generic data type so switching persistence
    // does not require refactoring in the Repository
    object Find(long id);
}
public interface IBlogFactory
{
    // Accepts generic data type so switching persistence
    // does not require refactoring in the Repository
    Blog Make(object data);
}
public interface IBlogRepository
{
    Blog Find(long id);
}
public class SqlBlogGateway : IBlogGateway
{
    public object Find(long id)
    {
        DataTable table = // Find from database
        DataRow row = table.Rows.Count == 1
                    ? table.Rows[0]
                    : null;

        // Implicit cast from DataRow to object (this code smells)
        return row;
    }
}
public class SqlBlogFactory : IBlogFactory
{
    public Blog Make(object data)
    {
        // Explicit cast from object to DataRow (this code smells)
        DataRow row = (DataRow)data;
        Blog blog = new Blog(long.Parse(row["ID"].ToString()))
        {
            Title = row.Field<string>("TITLE")
        };

        return blog;
    }
}
public class BlogRepository : IBlogRepository
{
    private IBlogFactory factory;
    private IBlogGateway gateway;

    public BlogRepository(IBlogFactory factory, IBlogGateway gateway)
    {
        this.factory = factory;
        this.gateway = gateway;
    }

    public Blog Find(long id)
    {
        object data = gateway.Find(id);

        if (data == null)
            return null;

        return factory.Make(data);
    }
}
```

Notes:

- CAUTION: need to be mindful of what gateway returns and have the factory make use of it
- Alternative: drop factory if it's not needed (combine Gateway and Repository class and call it either Gateway or Repository)

### MixIn

Sources:

- https://stackoverflow.com/questions/533631/what-is-a-mixin-and-why-is-it-useful
- https://www.pythontutorial.net/python-oop/python-mixin/#:~:text=What%20is%20a%20mixin%20in,t%20define%20a%20new%20type.

888

A mixin is a special kind of multiple inheritance. There are two main situations where mixins are used:

- You want to provide a lot of optional features for a class.
- You want to use one particular feature in a lot of different classes.

Example 1 - make list immutable (e.g. werkzeug repo)

```python
class MyList(ImmutableListMixIn, list):
    pass
```

Why not just create an immutable list then have other classes inherit from that? Why is this necessary?

- Maybe you want to inherit from an unchangeable subclass of list which is mutable.

Example 2 - convert object to dict ([link](https://www.pythontutorial.net/python-oop/python-mixin/#:~:text=What%20is%20a%20mixin%20in,t%20define%20a%20new%20type.))
```python
class Employee(DictMixIn, JSONMixIn, Person):
    pass
```

### Middleware

Source:

- https://www.youtube.com/watch?v=_GJKAs7A0_4

Middleware is basically backend logic that runs between receiving an http request and returning the response.

Examples:

- logging details of requests
- authentication check for protected routes
- parse JSON from requests
- return 404 pages

### Anti-Pattern

- source: https://stackoverflow.com/questions/980601/what-is-an-anti-pattern

**Anti-patterns** are certain patterns in software development that are considered bad programming practices (e.g. God object). As opposed to design patterns which are common approaches to common problems which have been formalized and are generally considered a good development practice, anti-patterns are the opposite and are undesirable.

### Data Transfer Object

### Domain Objects

### Anemic Domain Model

Wikipedia definition: The Anemic domain model is a programming [Anti-pattern](https://en.wikipedia.org/wiki/Anti-pattern) where the [domain objects](https://en.wikipedia.org/wiki/Domain_objects) contain little or no [business logic](https://en.wikipedia.org/wiki/Business_logic) like validations, calculations, rules, and so forth. The business logic is thus baked into the architecture of the program itself, making refactoring and maintenance more difficult and time-consuming.

(expand)