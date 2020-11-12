# Optional properties

* `color?: string;`
* The property name of an optional property is followed by a ? At the end of the declaration.
* The advantage of it is it can prevent the use of properties that are not part of the interface.

# Readonly properties

* `readonly x: number;`
* A read-only array is an array which is removed all mutating methods.
* Variables use const whereas properties use `readonly`.

# Excess Property Checks

* "option bags" will check excess properties which are unnecessary.
* option bags with a string index signature
  *  However you can add a string index signature in the "option bags" interface if you're sure that the object can have some extra properties.
  *  The difference to the normal interface is that it isn't allowed without any optional property.

# Function Types

* call signature in the interface

```
interface SearchFunc {
  (source: string, subString: string): boolean;
}
```

# Indexable Types

* 