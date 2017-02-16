## Contents
* [The Basic](#the-basic)
* [Constants](#constants)
* [Pointers, Arrays, and Loops](#pointers-arrays-and-loops)
* [Important uses of reference](#important-uses-of-reference)
* [exception and assertion](#exception-and-assertion)
* [Function](#functions)

### The Basic
* C++ offers variety of notations for expressing initialization, such as =
* Other universal form based on curly-brace-delimited initilier list:

```C++
#include <iostream>

using namespace std;

int main()
{
  int  d1{2.5};// gives out compilation error
  int d1 = {2.5}; // same as above, here '=' is redundant
  int d2 = 2.5; // d2 will hold 2
  cout << d1;
}
```

* The `=` form is traditional and dates back in C, but if in doubt, use the general `{}`-list form. If nothing else, it saves you from the conversions that lose information( **narrowing conversion**).

```C++
  int i1 = 7.2; // i1 becomes 7 (surpr ise?)
  int i2 {7.2}; // error : floating-point to integer conversion
  int i3 = {7.2}; // error : floating-point to integer conversion (the = is redundant)
```

* Note that a _**constant cannot be left uninitialized.**_ A variable should only be  left uninitialized in extremely rare condition.
* **user defind types (such as string, vector, Matrix, Motor controller) can be defined to be implicitly initialized?  How??** :punch: ---> wait for **constructor**

* When defining a variable, you don’t actually need to state its type explicitly when it can be
deduced from the initializer:

```C++
auto b = true; // a bool
auto ch = 'x'; // a char
auto i = 123; // an int
auto d = 1.2; // a double
auto z = sqrt(y); // z has the type of whatever sqr t(y) retur ns
```

* With `auto`, we use the `= `because there is no potentially troublesome type conversion involved. :+1:

* We use `auto` where we don’t hav e a specific reason to mention the type explicitly.We want to be explicit about a variable’s range or precision (e.g., double rather than float). ‘‘Specific
reasons’’ include:
  * The definition is in a large scope where we want to make the type clearly visible to readers
of our code.
  * We want to be explicit about a variable’s range or precision (e.g., double rather than float).

The important point is, Using `auto`, we avoid redundancy and writing long type names. This is especially important in **generic programming** where the exact type of an object can be hard for the programmer to know and the type names can be quite long. (_more on iterators_)


## Constants
C++ support two notion of immutability.

* `const`: meaning roughly ‘‘**I promise not to change this value**.’’ This is used primarily to
specify interfaces, so that data can be passed to functions without fear of it being modified.
The compiler enforces the promise made by `const`
* `constexpr`: meaning roughly ‘‘to be evaluated at compile time.’’ This is used primarily to
specify constants, to allow placement of data in **read-only memory** (where it is unlikely to
be corrupted) and for performance.
const int dmv = 17; // dmv is a named constant
```C++
const int dmv = 17; // dmv is a named constant
int var = 17; // var is not a constant
constexpr double max1 = 1.4∗square(dmv); // OK if square(17) is a constant expression
constexpr double max2 = 1.4∗square(var); // error : var is not a constant expression
const double max3 = 1.4∗square(var); //OK, may be evaluated at run time
double sum(const vector<double>&); // sum will not modify its argument (§1.8)
vector<double> v {1.2, 3.4, 4.5}; // v is not a constant
const double s1 = sum(v); // OK: evaluated at run time
constexpr double s2 = sum(v); // error : sum(v) not constant expression
```

## Pointers, Arrays, and Loops

```C++
char v[6];  // array of 6 characters
char∗p;    //pointer to character
char∗ p = &v[3]; // p points to v’s four th element
char x = ∗p; //*p is the object that p points to
```
![pointer](images/1_pointer.PNG)

Consider copying ten elements from one array to another:

```C++
//program 1
void copy_fct()
{
int v1[10] = {0,1,2,3,4,5,6,7,8,9};
int v2[10]; // to become a copy of v1
for (auto i=0; i!=10; ++i) // copy elements
v2[i]=v1[i];
// ...
}
```


```C++
//program 2
void print()
{
int v[] = {0,1,2,3,4,5,6,7,8,9};
for (auto x : v) // for each x in v
cout << x << '\n';
for (auto x : {10,21,32,43,54,65})
cout << x << '\n';
// ...
}
```
Note that we don’t have to specify an array bound when we initialize it
with a list. The range-`for`-statement can be used for any sequence of elements

If we didn’t want to copy the values from v into the variable x, but rather just have x refer to an
element, we could write:


```C++
void increment()
{
int v[] = {0,1,2,3,4,5,6,7,8,9};
for (auto& x : v)
    ++x;
// ...
}

```
In a declaration, the unary suffix` &` means ‘‘**reference to.**’’ A reference is similar to a pointer,
except that **you don’t need to use a prefix** `∗ `to access the value referred to by the reference. Also, a reference **cannot be made to refer to a different object after its initialization**.

### Important uses of reference
* References are particularly useful for specifying function arguments. For example
```C++
void sort(vector<double>& v); // sort v
```
By using a reference, we ensure that for a call `sort(my_vec)`, we do not copy `my_vec` and that it
really is `my_vec` that is sorted and not a copy of it.

When we don’t want to modify an argument, but still don’t want the cost of copying, we use a
`const` reference. For example:

```C++
double sum(const vector<double>&)
```

* Functions taking const references are very common.
* When used in declarations, operators (such as &, ∗, and [ ]) are called declarator operators:

```C++
T a[n]; // T[n]: array of n Ts
T∗ p; // T*: pointer to T
T& r; // T&: reference to T
T f(A); // T(A): function taking an argument of type A returning a result of type T
```


### Exception and Assertion
Exception reports errors found at the run time. If an error can be found at compile time, it is usually prefable to do so. Assertion will help you catch the error at compile time thus saving time


### Function Overloading
* Many functions with the same name, but different arguments
* The function called is the one whose arguments match the invocation
```C++
void printOnNewLine(int x)
{
    cout << "Integer: " << x << endl;
}
void printOnNewLine(char *x)
{
    cout << "String: " << x << endl;
}
```
* printOnNewLine(3) prints “Integer: 3”
*  printOnNewLine(“hello”) prints “String: hello”

```C++
void printOnNewLine(int x)
{
    cout << "1 Integer: " << x << endl;
}
void printOnNewLine(int x, int y)
{
    cout << "2 Integers: " << x << " and " << y << endl;
}
```
* printOnNewLine(3) prints “1 Integer: 3”
* printOnNewLine(2, 3) prints “2 Integers: 2 and 3”
* Note that function declaration need to occur before invocation
```C++
int foo()
{
      return bar()*2; // ERROR - bar hasn’t been declared yet
}
int bar()
{
      return 3;
}
```
* Solution 1: reorder function declarations
```C++
int bar()
{
    return 3;
}
int foo()
{
    return bar()*2; // ok
}
```

* Solution 2: use a function prototype; informs the compiler you’ll implement it later
```C++
int bar(); // function prototype
int foo()
{
    return bar()*2; // ok
}
int bar()
{
    return 3;
}
```
* Function prototypes should match the signature of the method, though argument names don’t matter

```C++
int square(int); //function prototype
int cube(int x)
{
    return x*square(x);
}
int square(int x)
{
    return x*x;
}
```

* **Function prototypes are generally put into separate header files**
  * Separates specification of the function from its implementation

```C++
// myLib.h - header
// contains prototypes
int square(int);
int cube (int);
```

```C++
// myLib.cpp - implementation
#include "myLib.h"
int cube(int x)
{
    return x*square(x);
}
int square(int x)
{
    return x*x;
}
```

### Recursion
* functiosn can call themselves
* fib(n) = fib(n-1) + fib(n-2) can be easily
expressed via a recursive implementation
```C++
int fibonacci(int n) {
if (n == 0 || n == 1) {
    return 1;
} else {
    return fibonacci(n-2) + fibonacci(n-1);
    }
}
```
