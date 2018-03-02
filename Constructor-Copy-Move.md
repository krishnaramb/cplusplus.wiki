#### Introduction
```c++
// program: 1
#include <iostream>
#include <string>
using namespace std;

string ident(string arg)        // string passed by value (copied into arg)
{
    return arg;                 // return str ing (move the value of arg out of ident() to a caller)
}


int main ()
{
    string s1 {"Adams"};        // initialize str ing (constr uct in s1).
    s1 = ident(s1);            // copy s1 into ident()
                                // move the result of ident(s1) into s1;
                                // s1’s value is "Adams".
    string s2 {"Pratchett"};    // initialize str ing (constr uct in s2)
    s1 = s2;                    // copy the value of s2 into s1
                                // both s1 and s2 have the value "Pratchett".
}
```
Several functions are used here in program: 1.
  * A constructor initializing a `string` with a string literal (used for `s1` and `s2`)
  * A copy constructor copying a `string` (into the function argument arg)
  * A move constructor moving the value of a `string` (from `arg` out of `ident()` into a temporary
variable holding the result of `ident(s1)`)
  * A move assignment moving the value of a `string` (from the temporary variable holding the
result of `ident(s1)` into `s1`)
  * A copy assignment copying a `string` (from `s2` into `s1`)
  * A destructor releasing the resources owned by `s1`, `s2`, and the temporary variable holding the
result of `ident(s1)`

```c++
class X {
  X(Sometype);           // ‘‘ordinary constructor’’: create an object
  X();                   //default constructor
  X(const X&);           // copy constructor
  X(X&&);                //move constructor
  X& operator=(const X&);// copy assignment: clean up target and copy
  X& operator=(X&&);     // move assignment: clean up target and move
  ˜X();                  //destructor: clean up
  // ...
};
```
* There are five situations in which an object is copied or moved:
  * As the source of an assignment
  * As an object initializer
  * As a function argument
  * As a function return value
  * As an exception
* In all cases, the copy or move constructor will be applied
* In addition to the initialization of named objects and objects on the free store, constructors are
used to initialize temporary objects and to implement explicit type conversion

### Constructors and Destructors
* We can specify how an object of a class is to be initialized by defining a constructor
* To complement constructors, we can define a destructor to ensure **‘‘cleanup’’** at the point of
destruction of an object (e.g., when it goes out of scope).
* **Some of the most effective techniques for
resource management in C++ rely on constructor/destructor pairs**
* 
