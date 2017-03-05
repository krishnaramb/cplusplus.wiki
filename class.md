### class
* A class is a  user-defined datatype which groups together related pieces of information
* An instance is an occurrence of a class.
Different instances can have their own set of
values in their fields.

In C++, struct and class are essentially the same, except structs’ default access modifier is public
```C++
class Point {
    public:
    double x;
    double y;
};
```

```C++
struct Point {
    double x;
    double y;
};
```

essentially these two are same thing

* struct: public by default
* class: private by default

```C++
struct Point {
    double x, y;
};

// equivalent to
struct Point {
    public:
    double x, y;
    };
```

```C++
class Point {
    double x, y;
};
//equivalent to
class Point {
    private:
    double x, y;
};
```


**Q. Find  the issue of the following code?**
```C++
#include<iostream>
#include<string.h>
using namespace std;

class Vehicle{
protected:
  string license;
  int year;
public:
  Vehicle(const string & mylicense, const int myyear):license{mylicense},year{myyear}{cout<<"supperclass const called";}
  const string getDesc() {return license + "from";}
  const string & getLicense() const{return license;}
  const int getYear() const{return year;}

};

class Car:Vehicle{
  string style;

public:
  Car(const string & mylicense,const int my_year, const string & mystyle):Vehicle(mylicense,my_year),style{mystyle}{}
  const string & getStyle() const{return style;}

};
  int main()
  {
    Car car1("california",2013,"Honda");
    cout<<car1.getStyle();
    cout<<car1.getDesc();
    cout<<car1.getYear();
    return 0;
  }

```
