##Lambda Expression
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
