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

source:

- (optional) https://stackoverflow.com/questions/1051182/what-is-a-data-transfer-object-dto

A data transfer object (DTO) is an object that is used to encapsulate data, and send it from one subsystem of an application to another. 

One way to use them is when you're sending data between the backend and frontend (via json, protobuf, etc). 

Another way to use a DTO is to create a class so that instances are passed as input to a particular function/method. This can help clean up the function interface since instead of passing say 5 variables to the function as arguments, you can just pass 1 DTO object.

Relation with Protobuf: Protobuf is a language to define DTOs.

### Domain Objects

source

- (optional) https://stackoverflow.com/questions/6154311/what-is-the-difference-between-domain-objects-pocos-and-entities

Domain objects are objects from the business specific area that represent something meaningful to the domain expert. Domain objects are mostly represented by entities and value objects. Generally speaking, most objects that live in domain layer contribute to the model and are domain objects.

Comparison with entity

- An **entity** is an object fundamentally defined not by its attributes, but by a thread of continuity and identity (meaning it must have Id).
- domain object can be an entity

Comparison with POCO

- **POCO** - A simple object without complicated logic, usually it has just a few properties and is used with ORM or as a Data Transfer Object

### Anemic Domain Model

source

- https://link-intersystems.com/blog/2011/10/01/anemic-vs-rich-domain-models/

Wikipedia definition: The Anemic domain model is a programming [Anti-pattern](https://en.wikipedia.org/wiki/Anti-pattern) where the [domain objects](https://en.wikipedia.org/wiki/Domain_objects) contain little or no [business logic](https://en.wikipedia.org/wiki/Business_logic) like validations, calculations, rules, and so forth. The business logic is thus baked into the architecture of the program itself, making refactoring and maintenance more difficult and time-consuming.

Consider the following example from .

```java
public class Order {
   private BigDecimal total = BigDecimal.ZERO;
   private List<OrderItem> items = new ArrayList<OrderItem>();
   public BigDecimal getTotal() {
      return total;
   }
   public void setTotal(BigDecimal total) {
      this.total = total;
   }
   public List<OrderItem> getItems() {
      return items;
   }
   public void setItems(List<OrderItem> items) {
      this.items = items;
   }
}
public class OrderItem {
   private BigDecimal price = BigDecimal.ZERO;
   private int quantity;
   private String name;
   public BigDecimal getPrice() {
      return price;
   }
   public void setPrice(BigDecimal price) {
     this.price = price;
   }
   public int getQuantity() {
     return quantity;
   }
   public void setQuantity(int quantity) {
     this.quantity= quantity;
   }
...
}

public class OrderService {
   public void calculateTotal(Order order) {
      if (order == null) {
          throw new IllegalArgumentException("order must not be null");
      }
      BigDecimal total = BigDecimal.ZERO;
      List<OrderItem> items = order.getItems();
      for (OrderItem orderItem : items) {
          int quantity = orderItem.getQuantity();
          BigDecimal price = orderItem.getPrice();
          BigDecimal itemTotal = price.multiply(new BigDecimal(quantity));
          total = total.add(itemTotal);
     }
     order.setTotal(total);
   }
}
```
This code uses an anemic model, because the calculateTotal logic is outside the order class. Here are some issues with this.

- It sometimes requires exposing fields using getters/setters which should be private (e.g. total).
- domain class cannot verify that it's in a valid state
  - it relies on the programmer to know what he/she is doing to properly set up an order

Consider the following code.

```java
public class OrderTest {
/**
  * This test shows that an anemic model can be in an inconsistent state,
  * because it doesn't handle it's state changes. So an anemic model can
  * never guarantee that it is in a legal state. State handling of an anemic
  * model is placed outside that object in classes mostly named "Service",
  * "Helper", "Util", "Manager" etc.
  * <p>
  * <blockquote> The problem with an anemic model is that a client must know
  * in which state the object it uses is and which service methods it has to
  * call if it changes the state of an anemic model to keep the object in a
  * legal state. </blockquote>
  * </p>
  */
@Test
public void anAnemicModelCanBeInconsistent() {
     OrderService orderService = new OrderService();
     Order order = new Order();
     BigDecimal total = order.getTotal();
    /*
     * A new order has no items and therefore the total must be zero.
     */
     assertEquals(BigDecimal.ZERO, total);
     OrderItem aGoodBook = new OrderItem();
     aGoodBook.setName("Domain-Driven");
     aGoodBook.setPrice(new BigDecimal("30"));
     aGoodBook.setQuantity(5);
    /*
     * We break encapsulation here as we alter the internal state of the
     * order's item list. This is a common programming pattern when using
     * anemic models.
     */
     order.getItems().add(aGoodBook);
    /*
     * After we added an OrderItem. The Order object is in an illegal state.
     */
     BigDecimal totalAfterItemAdd = order.getTotal();
     BigDecimal expectedTotal = new BigDecimal("150");
     boolean isExpectedTotal = expectedTotal.equals(totalAfterItemAdd);
    /*
     * Of course the order's total can not be the expected total, because
     * anemic models do not handle their state changes.
     */
     assertFalse(isExpectedTotal);
    /*
     * To fix it we have to call the OrderService to re-calculate the total
     * and bring the Order object to a legal state again.
     */
     orderService.calculateTotal(order);
    /*
     * Now the order is in a legal state again.
     */
     BigDecimal totalAfterRecalculation = order.getTotal();
     assertEquals(expectedTotal, totalAfterRecalculation);
   }
}
```

To fix the code, we can do the following.

- move calculateTotal to the Order class
- have an explicit addItem method in the order class so we don't have to do `order.getItems().add(item);`
- have the OrderItem constructor take in necessary arguments and eliminate the set methods

### Domain-Driven Design

Sources

- (optional) https://www.youtube.com/playlist?list=PLZBNtT95PIW3BPNYF5pYOi4MJjg_boXCG
- (optional) https://www.youtube.com/watch?v=am-HXycfalo
- (optional) https://www.culttt.com/2014/11/12/domain-model-domain-driven-design#:~:text=The%20Domain%20Model%20is%20the%20important%20starting%20point%20when%20taking,aspects%20of%20a%20given%20problem.
- (optional) https://thedomaindrivendesign.io/what-is-tactical-design/
- (optional) https://www.jamesmichaelhickey.com/domain-driven-design-aggregates/
- (optional) https://medium.com/ingeniouslysimple/aggregates-in-domain-driven-design-5aab3ef9901d

Wikipedia
- Domain-driven design (DDD) is a software design focusing on modelling software to match a [domain](https://en.wikipedia.org/wiki/Domain_(software_engineering)) according to input from that domain's experts.
- In terms of object-oriented programming it means that the structure and language of software code (class names, class methods, class variables should match the [business domain](https://en.wikipedia.org/wiki/Business_domain). For example, if a software processes loan applications, it might have classes like LoanApplication and Customer, and methods such as AcceptOffer and Withdraw.

### Domain Model

The Domain Model is your organized and structured knowledge of the problem. The Domain Model should represent the vocabulary and key concepts of the problem domain and it should identify the relationships among all of the entities within the scope of the domain.
The Domain Model itself could be a diagram, code examples or even written documentation of the problem. The important thing is, the Domain Model should be accessible and understandable by everyone who is involved with the project.

#### Strategic design

The main objective in strategic is to define the Bounded contexts, the Ubiquitous Language and the Context Maps together with the entire project team, which are the domain experts and the technical team.

Strategic design has 3 main components.

- **Ubiquitous Language** - terminology in your domain that can be understood by all (e.g. developers, domain experts, etc) and used in your code, whiteboard discussions, etc.
  - "ubiquitous" definition from Google: present, appearing, or found everywhere.
- **Bounded Context** - A defined part of the software where particular terms, definitions, adn rules apply consistently. For example, in the domain of e-commerce, you have the following examples of contexts: sales, support, accounting, and order. In this example, each have their own interpretation of how customer should be modelled.
  - Each bounded context has its own ubiquitous language (and possibly a DB system and API).
- **Context Map** - how the bounded contexts relate to each other.

#### Tactical Design

Tactical design tools

- tools concerned with implementation details
- generally takes care of components inside a bounded context
- contrary to strategic design, tactical design is expected to change during product development

Tactical design involves the following building blocks

- entities
- value objects
- services
- repositories
- factories
- modules

##### Entities

An Entity is a potentially changeable object, which has a unique identifier. Entities have a life of their own within their Domain Model, which enables you to obtain the entire transition history of this Entity.

##### Value Objects

What differentiates a Value Object from an Entity is that, Value Objects are immutable and do not have a unique identity, are defined only by the values of their attributes. The consequence of this immutability is that in order to update a Value Object, you must create a new instance to replace the old one.

Examples of a value object.

- temperature
- person's name

##### Aggregates

It is one of the most important and complex patterns of Tactical Design, Aggregates are based on two other Tactical Standards, which are Entities and Value Objects. An Aggregate is a Cluster of one or more Entities, and may also contain Value Objects. The Parent Entity of this Cluster receives the name of Aggregate Root.

Alternative definition

- An aggregate is an encapsulation of entities and value objects (domain objects) which conceptually belong together. It also contains a set of operations which those domain objects can be operated on.
- For example, consider a car with its engine, lights, wheels, and body. Retrieving must retrieve those properties and saving must save those properties.

An aggregate always has a root entity.

##### Services

Services are stateless objects that perform some logic that do not fit with an operation on an Entity or Value Object.
They perform domain-specific operations, which can involve multiple domain objects.

##### Repositories

Repositories are mainly used to deal with storage, they abstract concerns about data storage. They are responsible for persisting Aggregates.

##### Factories

Factories are used to provide an abstraction in the construction of an Object, and can return an Aggregate root, an Entity, or an Value Object. Factories are an alternative for building objects that have complexity in building via the constructor method.

##### Events

Events indicate significant occurrences that have occurred in the domain and need to be reported to other stakeholders belonging to the domain. It is common for Aggregates to publish events.

##### Modules

Modules are little mentioned by the developers, however, their use can be very interesting.
Modules help us segregate concepts, can be defined as a Java package or a C# namespace, and always follow the Ubiquitous Language.

## Applied Coding Best Practices

### Implementing Pagination

source: https://mysql.rjweb.org/doc.php/pagination

- article goes over multiple attempts to arrive at the following solution

INDEX(topic, is_deleted, id)

```SQL
SELECT  *
    FROM  items
    WHERE topic = 'xyz'
      AND id > 876
      AND is_deleted = 0
    ORDER BY id ASC
    LIMIT 11
```

Note

- avoid OFFSET (slow for later pages)
- id is similar to datetime but guaranteed to be unique
- instead of deleting entries, have a is_deleted flag
- when getting 10 pages at a time, instead get 11 so you know you can have a "next page" button
- you can use `LIMIT 41 OFFSET 10` to get the next 4 pages in advance