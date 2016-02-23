##Lambda Expressions
####Swing button click function
**Old**
```Java
button.addActionListener(new ActionListener() {  
  public void actionPerformed(ActionEvent event) {
    System.out.println("button clicked");
  }
});
```

**Lambda**
```Java
button.addActionListener(event -> System.out.println("button clicked"));
```

####Import functional interfaces in Java
* `Predicate<T>`:  
  Arguments: T, Returns: boolean  
* `Consumer<T>`:  
  Arguments: T, Returns: void  
* `Function<T,R>`:  
  Arguments: T, Returns: R  
* `Supplier<T>`:  
  Arguments: None, Returns: T   
* `UnaryOperator<T>`:  
  Arguments: T, Returns: T  
* `BinaryOperator<T>`:  
  Arguments: (T, T), Returns: T  

##Streams
####Counting Example
**Old 1**
```Java
int count = 0;
for (Artist artist : allArtists) {
  if (artist.isFrom("London")) {
    count++;
  }
}
```

**Old 2**: use iterator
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

**New**: use internal iteration
```Java
long count = allArtists.stream().filter(artist -> artist.isFrom("London")).count();
```
