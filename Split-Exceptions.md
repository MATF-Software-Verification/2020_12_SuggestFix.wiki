Programmers have bad practice of not covering all exception cases in try blocks. All of them are handled by base Exception class in most higher programming languages. They should be splitted by excpetion types.

If we have:
```
try {
    URL url = new URL(”www.google.rs”) ;
}
catch (Exception e ) {
    System.out.println(”Error: ” + e.getMessage());
}
```

we should suggest:
```
catch (MalformedURLException e) {
    System.out.println(”Error :” + e.getMessage()) ;
}
```