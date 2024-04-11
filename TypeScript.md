Source:

- https://www.w3schools.com/typescript/index.php

```
npm install typescript --save-dev
tsc sandbox.ts  # compile
tsc sandbox.ts -w  # watch the file and compile when saved

tsconfig.json
{
  "include": ["src"],
  "compilerOptions": {
    "outDir": "./build"
  }
}
```

```Typescript
// Special types
let v: any = true;
v = "string"; // no error as it can be "any" type
Math.round(v); // no error as it can be "any" type
// `unknown` type is similar, but more complicated
// `null` and `undefined` are also types

let firstName: string = "Dylan";

(diameter: number) => {
  return diameter * Math.PI;
}

const names: string[] = [];

// The readonly keyword can prevent arrays from being changed.
const names: readonly string[] = ["Dylan"];
names.push("Jack"); // Error: Property 'push' does not exist on type 'readonly string[]'.

const ourReadonlyTuple: readonly [number, boolean, string] = [5, true, 'The Real Coding God'];

const car: { type: string, model: string, year: number } = {
  type: "Toyota",
  model: "Corolla",
  year: 2009
};

// Example with an optional property
const car: { type: string, mileage?: number } = { // no error
  type: "Toyota"
};
car.mileage = 2000;

// Index signatures can be used for objects without a defined list of properties.
const nameAgeMap: { [index: string]: number } = {};
nameAgeMap.Jack = 25; // no error
nameAgeMap.Mark = "Fifty"; // Error: Type 'string' is not assignable to type 'number'.

// Enums can be strings or numbers
enum CardinalDirections {
  North,  // first element init to 0 and auto-incremented after that
  East,
  South,
  West
}
enum CardinalDirections {
  North = 1,  // set initial value to 1 instead and auto-increment from that
  East,
  South,
  West
}
enum StatusCodes {
  NotFound = 404,
  Success = 200,
  Accepted = 202,
  BadRequest = 400
}

// Aliases: allow defining types with a custom name
type CarYear = number
type CarType = string
type CarModel = string
type Car = {
  year: CarYear,
  type: CarType,
  model: CarModel
}

// Interfaces are similar to type aliases, except they only apply to object types.
interface Rectangle {
  height: number,
  width: number
}

interface ColoredRectangle extends Rectangle {
  color: string
}

const coloredRectangle: ColoredRectangle = {
  height: 20,
  width: 10,
  color: "red"
};

// Union | (OR)
function printStatusCode(code: string | number) {
  console.log(`My status code is ${code}.`)
}


// Functions
function getTime(arg: boolean): number {
  return new Date().getTime();
}

function printHello(): void {
  console.log('Hello!');
}
function pow(value: number, exponent: number = 10) {
  return value ** exponent;
}
function add(a: number, b: number, ...rest: number[]) {
  return a + b + rest.reduce((p, c) => p + c, 0);
}
// Function alias
type Negate = (value: number) => number;

// as keyword: will directly change the typescript type of the given
//             variable (not the actual type though).
let x: unknown = 'hello';
console.log((x as string).length)
// equivalent to
console.log((<string>x).length);

// Classes
// has public, private, and protected modifiers
//  has readonly keyword
class Person {
  private readonly name: string;

  public constructor(name: string) {
    this.name = name;
  }

  public getName(): string {
    return this.name;
  }
}

interface Shape {
  getArea: () => number;
}

class Rectangle implements Shape {
  public constructor(
    protected readonly width: number, // defines and sets property width
    protected readonly height: number) {}

  public getArea(): number {
    return this.width * this.height;
  }
}
// override
class Square extends Rectangle {
  public constructor(width: number) {
    super(width, width);
  }

  // this toString replaces the toString from Rectangle
  public override toString(): string {
    return `Square[width=${this.width}]`;
  }
}

// abstract class
abstract class Polygon {
  public abstract getArea(): number;

  public toString(): string {
    return `Polygon[area=${this.getArea()}]`;
  }
}

class Rectangle extends Polygon {
  ...
}
```
GENERICS

```Typescript
// with functions
function createPair<S, T>(v1: S, v2: T): [S, T] {
  return [v1, v2];
}
console.log(createPair<string, number>('hello', 42)); // ['hello', 42]

// with classes
class NamedValue<T> {
  private _value: T | undefined;

  ...
}
let value = new NamedValue<number>('myNumber');
value.setValue(10);

// with type aliases
type Wrapped<T> = { value: T };
const wrappedValue: Wrapped<number> = { value: 10 };

// default type values AND extends
class NamedValue<S = string, T extends string> {
  ...
}

```