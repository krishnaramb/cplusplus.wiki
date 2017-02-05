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

* The = form is traditional and dates back in C, but if in doubt, use the general {}-list form. If nothing else, it saves you from the conversions that lose information( narrowing conversion).

```C++
  int i1 = 7.2; // i1 becomes 7 (surpr ise?)
  int i2 {7.2}; // error : floating-point to integer conversion
  int i3 = {7.2}; // error : floating-point to integer conversion (the = is redundant)
```

* Note that a _**constant cannot be left uninitialized.**_ A variable should only be  left uninitialized in extremely rare condition.
* **user defind types (such as string, vector, Matrix, Motor controller) can be defined to be implicitly initialized?  How??** :punch: ---> wait for **constructor**
