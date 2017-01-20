#Welcome to the cplusplus wiki!

##rvalue and lvalue
An lvalue (locator value) represents an object that occupies some identifiable location in memory (i.e. has an address).

rvalue are defined by exclusion which means every expression is either an lvalue or an rvalue. Therefore, from the above definition of lvalue, an rvalue is an expression that doens not represent an object occupying some identifiable location in memory.

- r-values: can not be on the lhs of assignment
- r-values: don't have an address
- l-values: can be on the lhs of assignment
- l-value:  do have an address

lets see one expale
```C++
int foo() {return 2;}

int main()
{
    foo() = 2;

    return 0;
}
```
when you compile it, you will get error as
```
prog.cpp: In function 'int main()':
prog.cpp:8:11: error: lvalue required as left operand of assignment
```

 ```C++   
 int arr[] = {1, 2};
 int* p = &arr[0];
 *(p + 1) = 10;   // OK: p + 1 is an rvalue, but *(p + 1) is an lvalue
```


The more details can be found in the following important links.
[example](http://eli.thegreenplace.net/2011/12/15/understanding-lvalues-and-rvalues-in-c-and-c)