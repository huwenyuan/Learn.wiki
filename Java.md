####Class.isInstance vs Class.isAssignableFrom
`clazz.isAssignableFrom(Foo.class)` will be true whenever the class represented by the `clazz` object is a superclass or superinterface of `Foo`.

`clazz.isInstance(obj)` will be true whenever the object `obj` is an instance of the class `clazz`.

That is:

`clazz.isAssignableFrom(obj.getClass()) == clazz.isInstance(obj)`
is always true.
