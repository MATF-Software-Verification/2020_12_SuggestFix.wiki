Programmers have bad practice of not analyzing excpetions each by each, and instead of that they handle all excpetions with base Exception class in most modern programming languages. In next example we will show how code can be improved:
`try {
    URL url = new URL(”www.google.rs”) ;
}
catch (Exception e ) {
    System.out.println(”Error: ” + e.getMessage());
}
// Catch block should look like this:
catch (MalformedURLException e) {
    System.out.println(”Error :” + e.getMessage()) ;
}`