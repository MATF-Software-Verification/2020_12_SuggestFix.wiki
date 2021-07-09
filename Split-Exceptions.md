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