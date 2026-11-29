# Software Design — Questions & Answers
## UML Structural Diagrams link: https://ferdous24005.github.io/UML_Structural_Diagrams/
---

## Question 1 (2 Marks)
**Question:**  
Define coupling and cohesion. Which one should a good design have a low level of, and which a high level?

**Answer:**
* **Coupling** is the degree of interdependence between software modules; a good design should have **low** coupling.
* **Cohesion** is how closely related and focused the responsibilities within a single module are; a good design should have **high** cohesion.

---

## Question 2 (2 Marks)
**Question:**  
The GoF patterns fall into three categories. Name the three categories and give two example patterns for each.

**Answer:**
* **Creational:** Singleton, Factory Method
* **Structural:** Adapter, Decorator
* **Behavioral:** Observer, Strategy

---

## Question 3 (2 Marks)
**Question:**  
List any four user interface design principles.

**Answer:**
* **Consistency:** Keep layouts, terminology, and interactions uniform across screens so users can predict behavior.
* **Visibility of system status:** Give clear, timely feedback so users always know what is happening.
* **User control and freedom:** Support clear navigation, undo/redo, and easy exits from unintended states.
* **Error prevention:** Design interfaces and constraints that stop mistakes before they happen rather than relying only on error messages.

---

## Question 4 (4 Marks)
**Question:**  
Explain the roles of the Model, the View and the Controller in the MVC style. Why is separating presentation from the model considered an important design principle?

**Answer:**

### Roles in MVC
* **Model:** Manages application data, business logic, and state rules, and notifies observers or exposes state independently of how it is displayed.
* **View:** Renders the user interface by reading data from the Model and presenting it to the user.
* **Controller:** Handles user input and interactions, translates them into operations on the Model, and coordinates View updates.

### Why Separate Presentation from the Model?
* **Independent evolution:** UI layouts and technologies (web, mobile, desktop) can change without rewriting core domain logic, and business rules can change without breaking the UI.
* **Reusability and testability:** Core Model logic can be reused across multiple views or APIs and unit-tested cleanly without UI dependencies.
* **Maintainability:** Isolating concerns reduces unintended side effects and keeps code easier to read, debug, and divide among teams.

---

## Question 5 (4 Marks)
**Question:**  
Explain what the Data Mapper pattern does. How does it relate to the Domain Model and to Object-Relational Mapping (ORM)?

**Answer:**

### What Data Mapper Does
The **Data Mapper** pattern is a layer of mappers that moves data between objects and a database while keeping both independent of each other and of the mapper itself. Instead of domain objects knowing how to save, load, or query themselves from SQL/tables, a separate mapper translates object state into database rows/queries and reconstructs objects from query results.

### Relationship to Domain Model
* **Decouples business logic from persistence:** A rich **Domain Model** (entities, value objects, and business rules) stays focused on domain behavior without database code, SQL strings, or persistence annotations/methods polluting it.
* **Enables clean domain design:** Because objects do not depend on database schemas, you can structure entities and relationships naturally around domain rules rather than table layouts.

### Relationship to Object-Relational Mapping (ORM)
* **Architectural pattern vs. implementation tool:** **ORM** is the broader technique/framework category for mapping between object-oriented models and relational databases; **Data Mapper** is one major architectural approach used inside ORMs (contrasted with **Active Record**, where an object wraps a row and handles its own persistence).
* **How ORMs use it:** Data Mapper-style ORMs (such as Doctrine, Hibernate/JPA, or SQLAlchemy's core/mapper style) use dedicated mapper/entity-manager components to track object changes, build queries, and synchronize state with the database.

---

## Question 6 (5 Marks)
**Question:**  
Consider this class:
```java
class Controller {
    private boolean alarm;
    private Bell b;
    private Light l;

    public Controller(Bell ab, Light al) { alarm = false; b = ab; l = al; }
    public void alarmSignal() { alarm = true; }
    public void cancelAlarm() { alarm = false; System.out.println("False alarm !!"); }
    public void confirmAlarm() {
        if (alarm == true) {
            if (b != null) b.ring();
            if (l != null) l.open();
            alarm = false;
        } else
            System.out.println("False alarm !!");
    }
    public void stopAlarm() {
        if (b != null) b.stop();
        if (l != null) l.close();
    }
}
```
Calculate: (a) CBO (1 mark), (b) WMC using McCabe complexity (2 marks), (c) RFC (2 marks).

**Answer:**

### (a) Coupling Between Object Classes (CBO) = **2** (1 Mark)
CBO counts the number of other classes to which a class is coupled (by using their methods, attributes, types in fields/parameters/local variables, inheritance, etc.), excluding primitive types and standard library classes (`System`/`PrintStream` is typically excluded in standard Chidamber & Kemerer metric calculations).
* `Controller` uses attributes and constructor parameters of types **`Bell`** and **`Light`**, and invokes methods on them (`b.ring()`, `b.stop()`, `l.open()`, `l.close()`).
* Coupled classes = `{Bell, Light}` $\rightarrow$ **CBO = 2**.

### (b) Weighted Methods per Class (WMC) = **10** (2 Marks)
Using **McCabe’s cyclomatic complexity**, each method/constructor has a base complexity of $1$, plus $1$ for each decision point (`if`, `while`, `for`, `case`, etc.):

$$\text{WMC} = \sum_{i=1}^{n} c_i$$

1. `Controller(Bell ab, Light al)`: $0$ branches $\rightarrow c_1 = 1$
2. `alarmSignal()`: $0$ branches $\rightarrow c_2 = 1$
3. `cancelAlarm()`: $0$ branches $\rightarrow c_3 = 1$
4. `confirmAlarm()`: $3$ `if` statements (`alarm == true`, `b != null`, `l != null`) $\rightarrow c_4 = 1 + 3 = 4$
5. `stopAlarm()`: $2$ `if` statements (`b != null`, `l != null`) $\rightarrow c_5 = 1 + 2 = 3$

$$\text{WMC} = 1 + 1 + 1 + 4 + 3 = \mathbf{10}$$

*(Note: If the constructor is excluded, $\text{WMC} = 1 + 1 + 4 + 3 = 9$.)*

### (c) Response For a Class (RFC) = **10** (2 Marks)
$\text{RFC} = |M \cup R|$, the count of all local methods in the class ($M$) plus all distinct remote methods directly called by those methods ($R$).

* **Local methods ($M$, 5 including constructor):**
  1. `Controller(Bell, Light)`
  2. `alarmSignal()`
  3. `cancelAlarm()`
  4. `confirmAlarm()`
  5. `stopAlarm()`

* **Remote methods called ($R$, 5 distinct calls):**
  1. `PrintStream.println(String)` *(called in `cancelAlarm` and `confirmAlarm` — counted once)*
  2. `Bell.ring()`
  3. `Light.open()`
  4. `Bell.stop()`
  5. `Light.close()`

$$\text{RFC} = 5 + 5 = \mathbf{10}$$

*(Note: In exam conventions where constructors are excluded from $M$ and `System.out.println` is included, $\text{RFC} = 4 + 5 = \mathbf{9}$; if both constructor and `System.out.println` are excluded, $\text{RFC} = 4 + 4 = \mathbf{8}$.)*

---

## Question 7 (5 Marks)
**Question:**  
Consider this class:
```java
class Circle {
    private double cx, cy, radius;
    public Circle(double x, double y, double r) { cx = x; cy = y; radius = r; }
    public double area() { return 3.14 * radius * radius; }
    public void move(double dx, double dy) { cx += dx; cy += dy; }
}
```
Calculate LCOM2 (2.5 marks) and LCOM3 (2.5 marks). Show your values for $m$, $a$ and each $m(a_i)$, and say what the results mean for cohesion.

**Answer:**

### 1. Parameters ($m$, $a$, and $m(a_i)$)
Using Henderson-Sellers' definitions for **LCOM2** and **LCOM3** (including the constructor as a method, which is standard):
* **Number of methods ($m$):** $3$ (`Circle(...)`, `area()`, `move(...)`)
* **Number of attributes ($a$):** $3$ (`cx`, `cy`, `radius`)
* **Number of methods accessing each attribute ($m(a_i)$):**
  * $m(\text{cx}) = 2$ — accessed by `Circle(...)` and `move(...)`
  * $m(\text{cy}) = 2$ — accessed by `Circle(...)` and `move(...)`
  * $m(\text{radius}) = 2$ — accessed by `Circle(...)` and `area()`

$$\sum_{i=1}^{a} m(a_i) = 2 + 2 + 2 = 6$$

$$\text{Average } \mu(a) = \frac{1}{a} \sum_{i=1}^{a} m(a_i) = \frac{6}{3} = 2$$

### 2. LCOM2 Calculation (2.5 Marks)
$$\text{LCOM2} = 1 - \frac{\sum_{i=1}^{a} m(a_i)}{m \cdot a} = 1 - \frac{6}{3 \times 3} = 1 - \frac{6}{9} = \frac{3}{9} \approx \mathbf{0.333}$$

### 3. LCOM3 Calculation (2.5 Marks)
$$\text{LCOM3} = \frac{m - \frac{1}{a} \sum_{i=1}^{a} m(a_i)}{m - 1} = \frac{3 - 2}{3 - 1} = \frac{1}{2} = \mathbf{0.5}$$

*(Note: If the constructor is excluded, $m = 2$, $m(\text{cx}) = 1$, $m(\text{cy}) = 1$, $m(\text{radius}) = 1$, giving $\text{LCOM2} = 1 - \frac{3}{6} = 0.5$ and $\text{LCOM3} = \frac{2 - 1.5}{2 - 1} = 0.5$.)*

### 4. Interpretation for Cohesion
* Both LCOM2 and LCOM3 are **lack-of-cohesion** metrics bounded in $[0, 1]$ (for LCOM2) and $[0, 2]$ (for LCOM3), where **$0$ represents maximum cohesion** (every method accesses every attribute) and higher values indicate lower cohesion.
* Values of **$\text{LCOM2} \approx 0.333$** and **$\text{LCOM3} = 0.5$** indicate **moderate cohesion**: the methods do not all share every attribute (`area()` only uses `radius`, while `move()` only uses `cx` and `cy`), though the constructor ties all three attributes together.

---

## Question 8 (4 Marks)
**Question:**  
Compare Single Table, Class Table and Concrete Table Inheritance. For each, give one advantage and one disadvantage, and state which one needs joins when loading an object.

**Answer:**

| Strategy | Table Structure | Advantage | Disadvantage | Needs Joins on Load? |
| :--- | :--- | :--- | :--- | :--- |
| **Single Table Inheritance** | One table for the entire class hierarchy with a type discriminator column. | Fast reads with no joins across hierarchy levels. | Many nullable columns for subtype-specific attributes. | No |
| **Class Table Inheritance** | One table per class (superclass and subclasses) linked by foreign/primary keys. | Cleanly normalized schema with no unused columns per subtype. | Requires joins across tables to load a full object. | Yes |
| **Concrete Table Inheritance** | One separate table per concrete class containing all its inherited and own fields. | No joins needed to load a single concrete object. | Duplicated column definitions across concrete tables. | No |

* **Joins on load:** **Class Table Inheritance** requires joins when loading an object because a subclass instance's data spans its own table and ancestor tables.

---

## Question 9 (4 Marks)
**Question:**  
A graphics editor needs text views that can have any combination of a border, a scroll bar and a shadow. Analyze why using subclassing leads to a "class explosion", and how the Decorator pattern avoids it. State one liability of Decorator.

**Answer:**

### Why Subclassing Causes a "Class Explosion"
With **3** optional features (border, scroll bar, shadow) applied to a text view, static inheritance must create a separate subclass for every valid combination:
* **Exponential growth:** For $n$ independent optional features, full combination coverage requires $2^n$ subclasses ($2^3 = 8$ variants here: plain, border, scroll bar, shadow, border+scroll, border+shadow, scroll+shadow, and all three)—even more if feature ordering matters (such as a border outside vs. inside a scroll bar).
* **Rigid and hard to maintain:** Adding a single new feature doubles the number of subclasses needed, and ordering variants multiplies classes even further.

### How the Decorator Pattern Avoids It
The **Decorator** pattern composes responsibilities dynamically at runtime instead of encoding combinations in static subclasses:
* **Shared component interface:** Both the base `TextView` and each decorator (`BorderDecorator`, `ScrollBarDecorator`, `ShadowDecorator`) implement the same visual component interface.
* **Flexible wrapping:** Each decorator holds a reference to a wrapped component, delegates calls to it, and adds its own behavior before or after delegation. Any combination is assembled at runtime with just one class per feature.

### One Liability of Decorator
* **Object identity mismatch:** A decorated object is not identical (`==`) to the underlying component it wraps, which can break code that relies on strict reference identity or downcast checks to concrete component types *(other common liabilities include many small objects in memory and harder debugging through deep wrapper chains)*.

---

## Question 10 (4 Marks)
**Question:**  
A teammate wants to make the database access class a Singleton "because we only need one connection". Evaluate this decision using the benefits and liabilities of Singleton. Would you accept it? Justify your answer.

**Answer:**

### Evaluation Using Singleton Benefits and Liabilities
* **Potential benefit:** Guarantees a single, controlled access point in memory and avoids repeatedly instantiating the database access wrapper across the application.
* **Key liabilities:**
  * **Global state & tight coupling:** Acts like a global variable, hiding dependencies and coupling callers directly to the concrete Singleton class rather than an abstraction.
  * **Testing difficulties:** Shared mutable state persists across tests, making unit testing in isolation difficult without workarounds or resets.
  * **Concurrency & pooling mismatch:** A single shared connection can become a bottleneck or fail under concurrent requests—real applications typically use a **connection pool** rather than one raw connection.

### Recommendation: Reject (Do Not Accept)
I would **not** accept making the database access class a Singleton.
* **Justification:** "We only need one connection" confuses *instance management / connection pooling* with *Singleton*. Instead of hardcoding a global Singleton, pass a database/connection-pool dependency explicitly (dependency injection) or manage pooled connections externally so the class stays decoupled, testable, and scalable under concurrent load.

---

## Question 11 (4 Marks)
**Question:**  
A navigation app must calculate routes for walking, car and public transport, and the user must be able to switch the mode at runtime. Design a solution using the Strategy pattern. Give the class diagram (or a Java skeleton) showing the Context, the Strategy interface and at least three concrete strategies. Explain how a new mode (e.g. cycling) can be added without changing the Context.

**Answer:**

### Strategy Pattern Design (Java Skeleton)
```java
interface RouteStrategy {
    void buildRoute(String origin, String destination);
}

class WalkingStrategy implements RouteStrategy {
    @Override
    public void buildRoute(String origin, String destination) {
        // Compute pedestrian path and walking time
    }
}

class CarStrategy implements RouteStrategy {
    @Override
    public void buildRoute(String origin, String destination) {
        // Compute road route using traffic and turn rules
    }
}

class PublicTransportStrategy implements RouteStrategy {
    @Override
    public void buildRoute(String origin, String destination) {
        // Compute transit route using buses, trains, and schedules
    }
}

class Navigator { // Context
    private RouteStrategy strategy;

    public Navigator(RouteStrategy strategy) {
        this.strategy = strategy;
    }

    public void setStrategy(RouteStrategy strategy) {
        this.strategy = strategy; // Switch mode at runtime
    }

    public void navigate(String origin, String destination) {
        strategy.buildRoute(origin, destination);
    }
}
```

### Adding a New Mode (e.g., Cycling) Without Changing the Context
* **Create a new concrete strategy:** Implement `CyclingStrategy` from `RouteStrategy` with its own route-calculation logic.
* **No edits to `Navigator`:** Because `Navigator` depends only on the `RouteStrategy` interface and exposes `setStrategy(...)`, existing context code remains untouched (adhering to the Open/Closed Principle).
* **Plug in at runtime:** Pass or assign a `CyclingStrategy` instance via `setStrategy(new CyclingStrategy())` whenever the user selects cycling.
