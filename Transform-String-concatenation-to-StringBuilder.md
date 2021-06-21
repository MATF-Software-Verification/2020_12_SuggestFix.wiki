In Java, string objects are immutable, which means once it is created, you cannot change it.
So when we concatenate one string with another, a new string is created, and the older one
is marked for the garbage collector. The problem with this is if we need to concatenate a lot
of strings. To solve this problem, the `StringBuilder` class is used. It works like a mutable `String` object.
However, Java does this string concatenation using StringBuilder by default for simple cases.
If you need to concatenate inside a loop, you need to manually apply StringBuilder.

So if we have:
```
String example = "Numbers: ";
    ...
for (int i = 1; i < 10; i++) {
    example = example + i;
}
```

we should suggest:
```
StringBuilder builder = new StringBuilder(example);
for (int i = 1; i < 20; i++) {
    builder.append(i);
}
example = builder.toString();
```

Or if we have:
```
String example = "Dots: ";
    ...
while (example.length() < 20) {
    example = example + ".";
}
```

we should suggest:
```
StringBuilder builder = new StringBuilder(example);
while (example.length() < 20) {
	builder.append(".");
}
example = builder.toString();
```

But if we have something like:
```
String x = "Life";
x += "is wonderful";
```

we should not suggest anything.