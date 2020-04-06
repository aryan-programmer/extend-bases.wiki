# extend-bases: Documentation

- [`type Ctor`](#-type-ctor-)
- [`type InstanceArray<TBases extends Ctor[]>`](#-type-instancearray-tbases-extends-ctor----)
- [`type HasBasesArray<TBases extends Ctor[]>`](#-type-hasbasesarray-tbases-extends-ctor----)
- [`type HasBases<TBases extends Ctor[]>`](#-type-hasbases-tbases-extends-ctor----)
- [`function bases<TBases extends Ctor[]> (...baseClasses: TBases): new (...baseInstances: InstancesArray<TBases>) => HasBases<TBases>`](#-function-bases-tbases-extends-ctor-----baseclasses--tbases---new--baseinstances--instancesarray-tbases------hasbases-tbases--)
  * [Parameters](#parameters)
  * [Returns](#returns)
  * [Example](#example)
- [`function defineProperties<T extends object> (v: T, props: { [key: string]: any })`](#-function-defineproperties-t-extends-object---v--t--props-----key--string---any----)
  * [Parameters](#parameters-1)
  * [Example](#example-1)
- [`function isInstanceOf<T extends object, TBase extends Ctor> (v: T, cls: TBase): boolean`](#-function-isinstanceof-t-extends-object--tbase-extends-ctor---v--t--cls--tbase---boolean-)
  * [Parameters](#parameters-2)
  * [Return](#return)

## `type Ctor`

The type of the constructor of an object.

## `type InstanceArray<TBases extends Ctor[]>`

Specifies that the array contains all the instances of specified constructors in order.

## `type HasBasesArray<TBases extends Ctor[]>`

Specifies that the object has an array containing instances of all of the bases.

## `type HasBases<TBases extends Ctor[]>`

Specifies that the object is an intersection of all of the bases, and has an array containing all of the base instances.

## `function bases<TBases extends Ctor[]> (...baseClasses: TBases): new (...baseInstances: InstancesArray<TBases>) => HasBases<TBases>`

Returns a class which when "inherits" from all of the base classes.

This function isolates the method calls on the bases, so if any of the 2 bases share a property or method with the same name then, they will not affect each other.

When you access a property or method directly on `this` and not on `this.bases`, and it doesn't exist on the `this` instance, then the first base class with the method/property will be the one given precedence and its method/property will be the one given.

The returned class must be initialized with the <i><b>instances</b></i> of each of the respective base classes

Note: There is a caveat in setting properties, if you directly set a property in the constructor and the super class has the same property name then it will be overwritten, and the super class will refer to the same property, and things may break.
This is not due to this library, this is due to the inherent dynamic nature of JavaScript.
But, this library isolates the derived and base classes, ie prevents collision of their properties and methods.
Thus, this problem can be avoided by using the <code>defineProperties</code> method from this library, if you use the <code>bases</code> methods as well.

### Parameters

- ##### `...baseClasses: TBases(extends Ctor[])`: The base classes to be inherited.

### Returns

`new (...baseInstances: InstancesArray<TBases>) => HasBases<TBases>`: A constructor taking in the *instances* of the base classes.

### Example

```typescript
class Activatable {
	val: boolean;

	constructor (val: boolean) {
		this.val = val;
	}

	activate () {
		this.val = true;
	}

	deactivate () {
		this.val = false;
	}

	get (): boolean {
		return this.val;
	}
}

class Accumulator {
	val: number;

	constructor (result: number) {
		this.val = result;
	}

	add (val: number) {
		this.val += val;
	}

	get (): number {
		return this.val;
	}
}

// Now let’s declare a new class inheriting from both of the classes:
class NewClass extends bases(Activatable, Accumulator) {
	constructor () {
		// To initialize the bases create a new instance of them and pass them to the constructor of the super class, now you will no longer need the `super` keyword.
		super(
			new Activatable(true),
			new Accumulator(0),
		);
	}

	getBoth () {
		// To get a specific base use `this.base[index]` where index is the index of the base as given in the bases function.
		return `Gotten: ${this.bases[0].get()} ${this.bases[1].get()}`
	}
}

const n = new NewClass();
console.log(n.val); // true: The base given first is given preference.
console.log(n.get()); // true: The base given first is given preference, of course.
n.add(10);
n.deactivate();
console.log(n.val, n.bases[1].val); // false 10: The bases are isolated, one can't affect the other, not directly that is.
```

## `function defineProperties<T extends object> (v: T, props: { [key: string]: any })`

Defines the properties on the given object, the key  represents the name of the property and the value as the, well, value. 
Moreover, if the property name if prefixed with `readonly` then the property will be set to be readonly, ie non-writable, ie any attempts to edit it in strict mode will fail with a `TypeError`.

Use this function to set the properties of the objects inheriting from multiple base classes.

### Parameters

- `v: T`: The object on which to define the properties.
- `props: { [key: string]: any }`: A object with the keys as the property names and the values as the values of the properties.

### Example

```typescript
defineProperties(this, {
    <prop>: <value>, // Define a property on `this` with the name <prop> and value <value>
    "readonly <>": <value>, // Define a readonly property on `this` with the name <prop> and value <value>, readonly ie any attempts to edit it in strict mode will fail with a TypeError.
});
```

## `function isInstanceOf<T extends object, TBase extends Ctor> (v: T, cls: TBase): boolean`

Checks if the value `v` is an instance of the class `cls`. 
This function takes into account the multiple base classes.

### Parameters

- `v: T`: The object to check.
- `cls: TBase(extends Ctor)`: The constructor of the class to check.

### Return

`boolean`: Whether or not the object `v` is an instance of the given class `cls`.