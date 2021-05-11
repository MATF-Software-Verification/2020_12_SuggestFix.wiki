### Case 1:
If we have  <br>
<pre>{
 int x; 
}
</pre> <br> or <br>
<pre>{
 int x = 5; 
}
</pre>
x not used in block anywhere
we suggest to remove x <br>
### Case 2:
If we have  <br>
<pre>
private int miniMethod(int x, int y, int z) {
 int a = x + y;
 return a;
} 
</pre>
we should suggest to remove z <br>
### Case 3:
If we have  <br>
<pre>
@Override
public int miniMethod(int x, int y, int z) {
 int a = x + y;
 return a;
} 
</pre>
we shouldn't suggest anything <br>
### Case 4:
If we have  <br>
<pre>
public static void main(String[] args) {
 ...
} 
</pre>
we shouldn't suggest anything <br>