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
