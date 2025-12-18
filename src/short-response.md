# Short Response

## Question 1

For each scenario, identify whether the relationship is **inheritance** or **composition**, and provide a brief explanation.

For example, a `Song` and a `MediaItem` have an inheritance relationship because "a song is a type of media item". Meanwhile a team and player have a composition relationship because "a team has many players".

1. A `Car` class and an `Engine` class, where a car contains an engine
2. A `Dog` class and an `Animal` class, where a dog is a type of animal
3. A `Classroom` class and a `Student` class, where a classroom contains multiple students
4. A `Rectangle` class and a `Shape` class, where a rectangle is a type of shape
5. A `Computer` class and a `CPU` class, where a computer contains a CPU
6. A `Manager` class and an `Employee` class, where a manager is a type of employee

### Response 1

1. **Composition:** A `Car` contains an `Engine` because a car has an engine. The engine is a part of the car, not a type of car.

```js
class Engine {
    constructor(type) { this.type = type; }
}
class Car {
    constructor(engine) { this.engine = engine; }
}
const myEngine = new Engine("V6");
const myCar = new Car(myEngine);
```
2. **Inheritance:**  A `Dog` is a type of `Animal` because a dog shares general animal characteristics but adds its own behavior.

```js
class Animal { eat() { console.log("Eating"); } }
class Dog extends Animal { bark() { console.log("Bark!"); } }
```
3. **Composition:** A `Classroom` has many `Student` objects because the classroom is made up of students.

 ```js
class Student { constructor(name) { this.name = name; } }
class Classroom {
    constructor() { this.students = []; }
    addStudent(student) { this.students.push(student); }
}
```
4. **Inheritance:** A `Rectangle` is a type of `Shape` because it shares common shape characteristics like area or perimeter methods but is more specific.
```js
class Shape { area() { return 0; } }
class Rectangle extends Shape {
    constructor(width, height) { super(); this.width = width; this.height = height; }
    area() { return this.width * this.height; }
}
```
5. **Composition:** A `Computer` contains a `CPU` because the computer has a CPU as a component.
```js
class CPU { constructor(speed) { this.speed = speed; } }
class Computer { constructor(cpu) { this.cpu = cpu; } }
```
6. **Inheritance:**  A `Manager` is a type of `Employee` because a manager shares employee traits but has additional responsibilities.
```js
class Employee { constructor(name) { this.name = name; } }
class Manager extends Employee { manage() { console.log("Managing team"); } }
```

---

## Question 2

In Problem 1, you are asked to implement a `Song`, `Podcast`, and `Audiobook` classes that all extend the `MediaItem` base class. Each class has their own `play()` method. This demonstrates **polymorphism**.

In your own words, explain what polymorphism means and why it is useful. Use the `MediaItem` example from this assignment to support your explanation.

### Response 2

**Polymorphism** is the ability of different classes to use the same method name but provide their own unique behavior. It is useful because it allows us to treat different objects the same way while preserving their specific behavior.\
In the `MediaItem` example:
```js
class MediaItem {
    constructor(title) { this.title = title; }
    play() { return `Playing: ${this.title}`; }
}

class Song extends MediaItem {
    constructor(title, artist) { super(title); this.artist = artist; }
    play() { return `Playing: ${this.title} by ${this.artist}`; }
}

class Podcast extends MediaItem {
    constructor(title, host) { super(title); this.host = host; }
    play() { return `Playing: ${this.title} with host ${this.host}`; }
}
```
Even though `song.play()` and `podcast.play()` are called the same way, they produce different outputs depending on the object. This makes code easier to maintain and extend because the same interface `play()` works for any type of media item.

---

## Question 3

In JavaScript classes, properties and methods can be either **instance-level** or **static**.

a) What is the difference between an instance property and a static property?

b) Give an example of when you would want to use a static property or method instead of an instance property or method.

### Response 3

a)
 #### Difference between instance and static properties:
Instance property belongs to a specific object created from a class. Each object can have different values.


Static property belongs to the class itself, not any individual object. All instances share access to static properties.

#### Example:

```js
class Example {
    static count = 0; // static property
    constructor(name) {
        this.name = name; // instance property
        Example.count++;
    }
}
const a = new Example("A");
const b = new Example("B");
console.log(a.name); // "A"
console.log(Example.count); // 2
```


b) 
#### When to use static property/method:
We use static when we want to track or operate on something related to the class as a whole, not a single object.


#### Example:

```js
class Player {
    static totalPlayers = 0;
    constructor(name) {
        this.name = name;
        Player.totalPlayers++;
    }
}
new Player("LeBron");
new Player("Curry");
console.log(Player.totalPlayers); // 2
```