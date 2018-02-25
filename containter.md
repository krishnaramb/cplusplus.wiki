### what is a container?
* A container is an **object holding a collection of elements**
* We need a mechanism to ensure that the memory allocated by the constructor
is deallocated; that mechanism is a **destructor**
  ```C++
  class Vector {
    private:
      double∗ elem; // elem points to an array of sz doubles
      int sz;
    public:
    Vector(int s) :elem{new double[s]}, sz{s} // constructor: acquire resources
    {
      for (int i=0; i!=s; ++i) // initialize elements
      elem[i]=0;
    }
    ˜Vector() { delete[] elem; } // destructor: release resources
    double& operator[](int i);
    int size() const;
  };
  ```

* The name of a destructor is the complement operator, `˜`, followed by the name of the class; it is the
complement of a constructor.
* Vector’s constructor allocates some memory on the free store (also
called the heap or dynamic store) using the new operator. The destructor cleans up by freeing that
memory using the delete operator.
* This is all done without intervention by users of Vector. The
users simply create and use Vectors much as they would variables of built-in types.
For example,
  ```C
  void fct(int n)
  {
    Vector v(n);
    // ... use v ...
    {
      Vector v2(2∗n);
      // ... use v and v2 ...
    } // v2 is destroyed here
    // ... use v ..
  } // v is destroyed here
  ```
* Vector obeys the same rules for naming, scope, allocation, lifetime, etc as does a built-in
type, such as int and char.
* consider a graphical illustration of a vector
![pointer](images/3_Vector.PNG)
* The constructor allocates the elements and initializes the Vector members appropriately. The destructor
deallocates the elements.
* The technique of acquiring resources in a
constructor and releasing them in a destructor, known as **Resource Acquisition Is Initialization or
RAII**, allows us to **eliminate** _‘‘naked new operations,’’_ that is, to avoid allocations in general code
and keep them buried inside the implementation of well-behaved abstractions
* Similarly, _‘‘naked
delete operations’’_ should be avoided. Avoiding naked **new** and naked **delete** makes code far less
error-prone and far easier to keep free of resource leaks

### Initializing Containers :punch:
* A container exists to hold elements, so obviously we need convenient ways of getting elements into
a container.
* we can initialize a container using the following two methods and are declared as below
  * **Initializer-list constructor:** Initialize with a list of elements.
  *  **push_back():** Add a new element at the end (at the back of) the sequence.
  ```C++
  class Vector {
    public:
      Vector(std::initializer_list<double>); // initialize with a list of doubles
      // ...
      void push_back(double); // add element at end, increasing the size by one
      // ...
  };
  ```
* The **`std::initializer_list `** used to define the **initializer-list constructor** is a standard-library type
known to the compiler: when we use a **{}-list**, such as `{1,2,3,4}`, the compiler will create **an object of
type initializer_list** to give to the program. So we can Write
  ```C++
  Vector v1 = {1,2,3,4,5}; // v1 has 5 elements
  Vector v2 = {1.23, 3.45, 6.7, 8}; // v2 has 4 elements
  ```
* Vector’s initializer-list constructor might be defined like this:
  ```C++
  Vector::Vector(std::initializ er_list<double> lst) // initialize with a list
  :elem{new double[lst.siz e()]}, sz{static_cast<int>(lst.siz e())}
  {
    copy(lst.begin(),lst.end(),elem); // copy from lst into elem
  }
  ```
