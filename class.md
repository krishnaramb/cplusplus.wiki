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
