# Lambda Expressions
## Pre-built functional interfaces
### Predicate group: all return boolean
#### *Single Argument*:
* **`Predicate<T>`**:  
  Arguments: T, Returns: boolean
* **`DoublePredicate`**:  
  Arguments: Double, Returns: boolean
* **`IntPredicate`**:  
  Arguments: Integer, Returns: boolean
* **`LongPredicate`**:  
  Arguments: Long, Returns: boolean
#### *Two Arguments*:
* **`BiPredicate<T,U>`**:  
  Arguments: T, U, Returns: boolean
-------------------------------

### Consumer Group: all return void  
#### *Single Argument*:
* **`Consumer<T>`**:  
  Arguments: T, Returns: void  
* **`DoubleConsumer`**:  
  Arguments: Double, Returns: void  
* **`IntConsumer`**:  
  Arguments: Integer, Returns: void  
* **`LongConsumer`**:  
  Arguments: Long, Returns: void  
#### *Two Arguments*:
* **`BiConsumer<T,U>`**:  
  Arguments: T, U, Returns: void  
* **`ObjDoubleConsumer<T>`**:  
  Arguments: Object, Double, Returns: void  
* **`ObjIntConsumer<T>`**:  
  Arguments: Object, Integer, Returns: void  
* **`ObjLongConsumer<T>`**:  
  Arguments: Object, Long, Returns: void
-------------------------------

### Function group: Return general type
#### *Single Argument*:
* **`Function<T,R>`**:  
  Arguments: T, Returns: R  
* **`DoubleFunction<R>`**:  
  Arguments: Double, Returns: R
* **`DoubleToIntFunction`**:  
  Arguments: Double, Returns: Integer  
* **`DoubleToLongFunction`**:  
  Arguments: Double, Returns: Long  
* **`IntFunction<R>`**:  
  Arguments: Integer, Returns: R  
* **`IntToDoubleFunction`**:  
  Arguments: Integer, Returns: Double  
* **`IntToLongFunction`**:  
  Arguments: Integer, Returns: Long  
* **`LongFunction<R>`**:  
  Arguments: Long, Returns: R  
* **`LongToDoubleFunction`**:  
  Arguments: Long, Returns: Double  
* **`LongToIntFunction`**:  
  Arguments: Long, Returns: Integer  
* **`ToDoubleFunction<T>`**:  
  Arguments: T, Returns: Double  
* **`ToIntFunction<T>`**:  
  Arguments: T, Returns: Integer  
* **`ToLongFunction<T>`**:  
  Arguments: T, Returns: Long  

#### *Dual Arguments*:
* **`ToDoubleBiFunction<T,U>`**:  
  Arguments: T, U, Returns: Double  
* **`ToIntBiFunction<T,U>`**:  
  Arguments: T, U, Returns: Integer  
* **`ToLongBiFunction<T,U>`**:  
  Arguments: T, U, Returns: Long  
-------------------------------

### Supplier group: no argument
* **`Supplier<T>`**:  
  Arguments: None, Returns: T  
-------------------------------

### Unary & Binary: arguments and returns are same type
* **`UnaryOperator<T>`**:  
  Arguments: T, Returns: T  
* **`BinaryOperator<T>`**:  
  Arguments: (T, T), Returns: T  

# Streams
*A* ***Stream*** *is a tool for building up complex operations on collections using a functional approach.*

####Counting Example
**Old 1**: use for loop
```Java
int count = 0;
for (Artist artist : allArtists) {
  if (artist.isFrom("London")) {
    count++;
  }
}
```

**Old 2**: use (*external*) iterator
```Java
int count = 0;
Iterator<Artist> iterator = allArtists.iterator();
while (iterator.hasNext()) {
  Artist artist = iterator.next();
  if (artist.isFrom("London")) {
    count++;
  }
}
```

**Why it's called external iterator?**  
**A: because in each iteration, the item is return back and did operation outside of collection.**

**New**: use *internal* iteration
```Java
long count = allArtists.stream().filter(artist -> artist.isFrom("London")).count();
```

**Why this is internal iteration?**  
**A: because it passes function into the stream and do operation inside stream.**

The `Stream` object does not return a new collection - it's a **recipe** for creating a new collection.  
Methods such as `filter` that build up the Stream recipe are ***lazy***.  
Methods such as `count` that generate a final value out of the `Stream` sequence are ***eager***.

###Common Stream Operations
* `collect(toList())`  
`collect(toList())` is an ***eager*** operation that generates a list from the values in a `Stream`. Example:  
```Java
List<String> collected = Stream.of("a", "b", "c").collect(Collectors.toList());
```  

* `map`  
If you've got a function that converts a value of one type into another, `map` lets you apply this function to a stream of values, producing **another stream** of the new values. Example:  
```Java
List<String> collected = Stream.of("a", "b", "hello")
                               .map(string -> string.toUpperCase()).collect(toList());
```  

* `filter`  
Any time you're looping over some data and checking each element, you might want to think about using the new `filter` method on `Stream`. Example:
```Java
List<String> beginningWithNumbers = Stream.of("a", "1abc", "abc1")
                                          .filter(value -> isDigit(value.charAt(0)))
                                          .collect(toList());
```

* `flatMap`  
`flatMap` lets you replace a value with a `Stream` and concatenates all streams together. Example:  
```Java
List<Integer> together = Stream.of(asList(1, 2), asList(3, 4))
                               .flatMap(numbers -> numbers.stream())
                               .collect(toList());
```
