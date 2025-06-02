## Agile

### What is Agile?

- project management approach
- involves breaking the project into phases
- emphasizes continuous collaboration and improvement
- teams follow a cycle of planning, executing, and evaluating.
- At its simplest, Agile simply means continuous incremental improvement through small and frequent releases

Sources:

- https://www.atlassian.com/agile
- https://www.thinkhdi.com/library/supportworld/2021/define-agile-in-simple-terms#:~:text=At%20its%20simplest%2C%20Agile%20simply,as%20a%20project%20management%20methodology.

### What is Scrum?

- (my usual project management system)
- sprints with
  - standup every morning
  - team retros/planning at the end

### What is CI/CD?

method of delivering apps by using automation

- Continuous Integration: built, test, merge
- Continuous Delivery: automates the release of that validated code to a repository
- Continuous Deployment: automates release of app to production

Sources

- https://www.redhat.com/en/topics/devops/what-is-ci-cd

## Software Design Principles

### What is SOLID?

- Single-responsibility: a class should do one thing and therefore it should have only a single reason to change.
- Open-Closed: classes should be open for extension (adding new functionality) and closed to modification (changing an existing class)
  - (we should be able to add new functionality without touching existing code for the class)
- Liskov Substitution: subclasses should be substitutable for their base classes
  - (e.g. square extending rectangle may break area tests written for rectangle)
- Interface Segregation: many client-specific interfaces are better than one general-purpose interface. Clients should not be forced to implement a function they do no need.
- Dependency Inversion: our classes should depend upon interfaces or abstract classes instead of concrete classes and functions

Source:

- https://www.freecodecamp.org/news/solid-principles-explained-in-plain-english/

## Object-Oriented Programming

- **protected keyword** - makes method or field accessible to the same class or subclasses
- **private keyword** - makes method or field accessible to the same class (not subclasses)
- **Abstraction** - "abstract" away complexity with simple functionality and hide implementation details the people doesn't need to know about when using the class
  - analogy: user of a TV remote doesn't need to to understand how a TV turns on to use it
- **Encapsulation** - it is the technique of making state private
- **Polymorphism** - when you can treat an object as a generic version of something, but when you access it, the code determines which exact type it is and calls the associated code (e.g. array of Vehicles which can have subclass type Car).
virtual keyword for C++

## Web Development

### What is RPC? Vs REST?

- Remote Procedure Call (RPC) and REST are two architectural styles in API design.
- Both use HTTP as the underlying protocol.
- RPC focuses on functions or actions, while REST focuses on resources or objects.
- Examples:
  - RPC: POST addProduct, POST getProduct
  - REST: POST products, GET products/123

Source:

- https://aws.amazon.com/compare/the-difference-between-rpc-and-rest/#:~:text=In%20Remote%20Procedure%20Call%20(RPC,on%20a%20specific%20server%20resource.

### What is gRPC?

- **gRPC** - specific implementation of RPC with optimizations (e.g. uses Protobuf by default, uses HTTP 2, etc)
  - gRPC, unlike REST, was designed specifically to allow developers to create high-performance APIs for microservice architectures across distributed data centers. 

Source:

- https://aws.amazon.com/compare/the-difference-between-grpc-and-rest/#:~:text=In%20gRPC%2C%20one%20component%20(the,updates%20data%20on%20the%20server.

### Cross-Origin Resource Sharing (CORS)

Sources:

- https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS
- https://aws.amazon.com/what-is/cross-origin-resource-sharing/#:~:text=Cross%2Dorigin%20resource%20sharing%20(CORS,resources%20in%20a%20different%20domain.

**Cross-Origin Resource Sharing (CORS)** is an HTTP-header based mechanism which defines a way for client web applications that are loaded in one domain can interact with resources in another.

Problem:

- Before CORS, one could log into a banking application and be tricked into loading a different website in a separate tab. The website would use cookie data to maliciously interact with the bank.

Solution:

- prevent bank servers from accepting requests from these 3rd party websites.

**current origin** - current browser URL

**cross-origin** - the third-party URL

Best practices

- avoid wildcards in your CORS requirements
- avoid null in your CORS requirements

## Databases

### Rough Notes

NoSQL

Document store (e.g. MongoDB)

What can you do with MongoDB?

- insert documents (key-value pairs)
- query documents (including and, or, greater than, etc)
- update documents

## Systems Design

### Rough Notes

**Consistency**  = getting the right answer (or error if not possible) consistently

- weak consistency - best attempt approach (e.g. video calls)
- strong consistency - synchronous (e.g. SQL DB, file systems)

Availability

- failover
  - active passive (aka master-slave)
  - active active (aka master-master)

(why is it called weak consistency?)

### What is a CDN? Push vs Pull?

Content delivery network is a network of servers around the world to ensure that data gets returned from a nearby server geographically. These servers are kind of like a cache for the content.

- **Push CDN** - developers push content to the origin server which automatically populates the servers
- **Pull CDN** - CDN servers retrieve resource from origin server when missing

#### Push vs Pull CDN

Push CDN advantages

- flexible (can specify which content will be pushed to the CDN server, when it expires, and when it has to be updated
- keeps traffic on origin server low

Pull CDN advantages

- easy to set up
- saves server space (only updates cache when request is sent)

Pull CDN disadvantages

- slower user experience (spend time going to origin server)

When to use push CDN

- prioritize latency over server space
- large downloads over small downloads
- want flexibility
- minimal changes

Examples:

- image host -> pull
- software repository -> push

## Other

- **Integration Tests** - (testing how modules interact together)
- **Unit Tests** - (testing a particular module)
- **Regression Tests** - tests that ensure no regression (e.g. tests for bug fixes)

### What Happens When You Type a URL and Press Enter?

When you type a URL into a web browser and press Enter, the browser initiates a sequence of events to connect to the server and retrieve the requested webpage. First, the browser uses the Domain Name System (DNS) to translate the domain name into an IP address, which is a unique numerical address for the server. Then, a TCP connection is established with the server, and the browser sends an HTTP request to retrieve the page. Finally, the server processes the request and sends back the webpage content, which the browser then renders and displays. 

Source: Google AI Overview

Addition: cache is checked before DNS

## React

1) What do you like/dislike about react?

    - like: JSX
    - dislike: state management gets complicated

2) (Class components)

3) What are React hooks?

    - e.g. useState

4) Why use hooks over classes?

    - simpler and shorter syntax
    - code reusability

5) (useMemo and useCallback)

6) 3 ways to share logic across components?

    1) (Higher order components)
    2) (Render props pattern)
    3) Custom hooks

7) What are some of the packages that you use along with React?

    - react redux
    - ???

8) How do you decide whether to choose Context API or Redux?

    - depends on the app size and complexity

9) Why should you dispatch an action to update the state and not update store directly?

    - Redux has a unidirectional data flow which ensures predictability and traceability

10) In a reducer why should you return a new object as state and not modify the existing state object?

    - It allows redux to detect changes in the state more easily
    - It helps with debugging

## JavaScript Syntax to Remember for Leetcode

1) For each in array
2) Object keys
3) Object keys iteration
4) Remove property
5) Is key in object
6) Array length
7) Sort array
8) Copy array
9) Array of N zeroes
10) Array of 0 ... N-1
11) In-place "map"


Answers

1) Use "of"

```JavaScript
var hi = [1, 2, 3];
for (let i of hi) {
    console.log(i);
}
```

2) `Object.keys`

3) for in 

```JavaScript
var hi = {"c": 1, "a": 2, "r": 3};
for (let key in hi) {
    console.log(key);
}
```

4) `delete hi.c`

5) `"c" in hi`

6) `arr.length`

7) `arr.sort(function(a, b){return a - b})` (IN-PLACE) compare function is necessary for numbers because it is lexicographical by default.

8) `[...arr]`

9) `Array(N).fill(0)` (IN-PLACE and returns itself!)

10) `[...Array(N).keys()].map(i => i+1)` OR `Array(N).fill().map((_, i) => i+1)` (map is NOT in-place)

    - note `.keys()` is an iterator

11) forEach `persons.forEach(item => item.salary += 1000);`