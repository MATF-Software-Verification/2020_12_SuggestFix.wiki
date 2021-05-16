It’s very unnecessary to initialize member variables to the following values: `0, false and null`,
because these values are the default initialization values of member variables in Java.
Therefore, if you know the default initialization values of member variables,
you will avoid unnecessary explicit initialization.

### Case 1:
If we have

```
private static String str = null;
```

we should suggest

```
private static String str;
```

### Case 2:
If we have

```
private int i = 2;
```

we shouldn't suggest anything

### Case 3:
If we have

```
private final boolean b = false;
```

we should suggest

```
private final boolean b;
```