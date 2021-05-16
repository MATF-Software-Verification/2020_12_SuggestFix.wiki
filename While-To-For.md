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