Looking for a code example?  
This page is the example page.

Factorial
```
int factorial(int num) {
    if num == 0 {
        return 1;
    } else {
        return factorial(num * factorial(num - 1));
    }
}
write(factorial(6));
```

99 Bottles of Beer on the Wall
```
int beer_count = 0;
write("99 bottles of beer on the wall");
while (beer_count < 100) {
    write("Take 1 down, pass it around\n%{beer_count} bottles of beer on the wall");
    beer_count = beer_count - 1;
}
```