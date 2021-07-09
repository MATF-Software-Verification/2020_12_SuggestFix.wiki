Programmers have bad practice of not analyzing excpetions each by each, and instead of that they handle all excpetions with base Exception class in most modern programming languages. In next example we will show how code can be improved:
`
<pre>try {
<pre>URL url = new URL(”www.google.rs”) ;
<pre>}
<pre>catch (Exception e ) {
<pre>System.out.println(”Error: ” + e.getMessage());
<pre>}
<pre>// Catch block should look like this:
<pre>catch (MalformedURLException e) {
<pre>System.out.println(”Error :” + e.getMessage()) ;
<pre>}
`