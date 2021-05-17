[Java practices - Return optional not null](http://www.javapractices.com/topic/TopicAction.do?Id=279&fbclid=IwAR2b7wLUuWn5nsWeEnEr5iCeC9OyEKBdNWDU2OFtWy-pjvUQpYA11XCn-T0)

### Case 1:
If we have  <br>
<pre>
int fieldX = 10;
private int giveMeInt(int parameterX){
    int x = 5;
    return x + parameterX + fieldX;
}
</pre>
Where any local variable, method parameter or field variable in return statement is primitive type, <br>
we don't suggest anything <br>

### Case 2:
If we have  <br>
<pre>
public List<Integer> getArticles() {
    List<Integer> articles = new ArrayList<>(5);
    return articles;
}
</pre>
Where local variable from return statement have some value, and there's no expression that can set variable to null, <br>
we don't suggest anything <br>

In any other case, e.g. <br>
<pre>
public List<Integer> getArticles() {
    List<Integer> articles = new ArrayList<>(5);
    articles = null;
    return articles;
}
</pre> <br>
We suggest user to change method type to: `Optional\<T\>` (e.g. `Optional<List<Integer>>`) <br>
and to change return statement to `Optional.ofNullable(return value)` (e.g. `return Optional.ofNullable(articles)`)
