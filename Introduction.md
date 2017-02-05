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
