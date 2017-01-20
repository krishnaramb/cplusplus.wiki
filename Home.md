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

what happens in the following code snippet?
```C++
#include <iostream>
using namespace std;

int& foo()
{
    return 2;
}

int main()
{
    foo() = 2;

    return 0;
}

```
The compiler will complain with rvalue as
```
prog.cpp: In function 'int& foo()':
prog.cpp:6:12: error: invalid initialization of non-const reference of type 'int&' from an rvalue of type 'int'
```
###more examples
Let's assume we have an integer variable defined and assigned to:
```C++
int var;
var = 4;
```
An assignment expects an lvalue as its left operand, and var is an lvalue, because it is an object with an identifiable memory location. On the other hand, the following are invalid:

```C++
4 = var;       // ERROR!
(var + 1) = 4; // ERROR!
```
Neither the constant `4`, nor the expression `var + 1` are lvalues (which makes them rvalues). They're not lvalues because both are temporary results of expressions, which don't have an identifiable memory location (i.e. they can just reside in some temporary register for the duration of the computation). Therefore, assigning to them makes no semantic sense - there's nowhere to assign to.

So it should now be clear what the error message in the first code snippet means. foo returns a temporary value which is an rvalue. Attempting to assign to it is an error, so when seeing foo() = 2; the compiler complains that it expected to see an lvalue on the left-hand-side of the assignment statement.

Not all assignments to results of function calls are invalid, however. For example, C++ references make this possible:

```C++
int globalvar = 20;

int& foo()
{
    return globalvar;
}

int main()
{
    foo() = 10;
    return 0;
}
```

Here foo returns a reference, which is an lvalue, so it can be assigned to. Actually, the ability of C++ to return lvalues from functions is important for implementing some overloaded operators. One common example is overloading the brackets operator `[] `in classes that implement some kind of lookup access. `std::map` does this:




```C++
```









 ```C++   
 int arr[] = {1, 2};
 int* p = &arr[0];
 *(p + 1) = 10;   // OK: p + 1 is an rvalue, but *(p + 1) is an lvalue
```


The more details can be found in the following important links.
[example](http://eli.thegreenplace.net/2011/12/15/understanding-lvalues-and-rvalues-in-c-and-c)