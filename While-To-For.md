`for (int i = 1; i < n; i++)` is a programming idiom, which is the usual way to code a task and therefore is recommended to write a loop in this way if it is possible. One of the reasons behind this is readability and the fact that with for loop you can manage to keep `i` within the scope of the loop instead of letting it escape to the rest of the code. Also with the use of for loop, you get the same results all wrapped up in just one line.

If we have:
```
int i = 0;
...
while (i < 10) {
    ...
    i++;
} 
```

we should suggest:
```
for (int i = 0; i < 10; i++) {
    ...
}
```