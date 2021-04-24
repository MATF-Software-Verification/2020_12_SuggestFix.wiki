### Case 1:
If we have  <br>
<pre>int x; 
x = 1 + 2; 
</pre>
we should suggest <br>
<pre>int x = 1 + 2;</pre>
### Case 2:
If we have  <br>
<pre>int x; 
...x is used in a block between these two lines...
x = 1 + 2; 
</pre>
we shouldn't suggest anything<br>
### Case 3:
If we have  <br>
<pre>int x; </pre>
and
<pre< x = 1 + 2; </pre>
is used in a block with a lower scope, we shouldn't suggest anything<br>