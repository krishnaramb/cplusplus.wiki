### Function Templates
* it allows us to work with **generic types**.
* Through templates, rather than repeating function code for each new type we wish to accommodate, we can create functions that are capable of using the same code for different types.
```C++
int sum(const int x, const int y) {
    return x + y;
}

double sum (const double x, const double y) {
  return x + y;
}
```
**The format for declaring a function template is:**
```C++
template <class identifier> function_declaration;
```
or
```C++
template <typename identifier> function_declaration;
```
So, we rewrite our sum function:
```c++
template <typename T>
  T sum(const T a, const T b) {
  return a + b;
}
```
To invoke a function template, we use:
```c++
function_name <type> (parameters);
```
For example,
```c++
int main() {
 cout << sum<int>(1, 2) << endl;
 cout << sum<float>(1.21, 2.43) << endl;
 return 0;
}
```
* The _identifier_ can be used in any way inside the function template, as long as the code makes sense after identifier is replaced with some type.
* It is also possible to invoke a function template without giving an explicit type, in cases where the generic type _identifier_ is used as the type for a parameter for the function.
```c++
int main() {
   cout << sum(1, 2) << endl;
   cout << sum(1.21, 2.43) << endl;
   std::cout<<sum(1,3.9)<<std::endl;  //ERROR no matching function for call to 'sum(int, double)'
   return 0;
 }
```
* Templates can also specify more than one type parameter. For example:
```c++
#include <iostream>
#include <string>

template <typename T, typename U>
U sum(const T a, const U b){
    return a + b;
}
int main()
{
 std::cout<<sum<int,float>(1,3.9)<<std::endl;
 std::cout<<sum<float,float>(1,3.9)<<std::endl;
 std::cout<<sum<float,int>(1,3.9)<<std::endl;
 std::cout<<sum(1,3.9)<<std::endl;
 std::cout<<sum(3.9,1)<<std::endl;
}
/*
4.9
4.9
4
4.9
4
*/
```
### Class Template
* Class templates are also possible, in much the same way we have written function templates:
```c++
#include <iostream>
#include <string>
using namespace std;

template <typename T>
class Point{
    private:
        T x, y;
    public:
        Point(const T u, const T v){
            x = u;
            y = v;
        }
        T getX() {return x;}
        T getY(){return y;}

};

int main()
{
    Point<float> fpoint(2.5, 3.4);
    Point<int> fpoint2(2.5, 3.4);
    cout<<fpoint.getX()<<", "<<fpoint.getY()<<endl;
    cout<<fpoint2.getX()<<", "<<fpoint2.getY()<<endl;
    return 0;
}
/*
2.5, 3.4
2, 3
*/
```
