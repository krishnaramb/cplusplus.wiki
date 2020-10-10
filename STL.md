### Introduction
* The STL consists of the iterator, container, algorithm, and function object parts of the standard
library.

### Container Overview
* A container holds a sequence of objects. Containers can be categorized like this:
  * **Sequence containers** provide access to (half-open) sequences of elements
  * **Associative containers** provide associative lookup based on a key
* **Container adaptors** provide specialized access to underlying containers.
* **Almost containers** are sequences of elements that provide most, but not all, of the facilities
of a container.

* The STL containers (_the sequence and associative containers_) are all resource handles **with copy
and move operations** :rose:
* All operations on containers provide the basic guarantee to
ensure that they **interact properly with exception-based error handling** :rose:
* _**Sequence Containers**_
    * `vector<T,A>`
      * A **contiguously allocated sequence** of `T`s;
        the default choice of container
    * `list<T,A>`
      * A **doubly-linked list** of `T`; use when you need to insert and delete
elements without moving existing elements
    * `forward_list<T,A>`
      * **A singly-linked list** of `T`; ideal for empty and very short sequences
    * `deque<T,A>`
      * **A double-ended queue of** `T`; a _cross between a vector and a list_;
      slower than one or the other for most uses
The `A` template argument is the **allocator**:punch:that the container uses _to acquire and release memory_
for example,
```c++
template<typename T, typename A = allocator<T>>
class vector {
  // ...
};
```
* **`A` is defaulted to `std::allocator<T>`  which uses `operator new()`and `operator delete()` when it
needs to acquire or release memory for its elements.**:hibiscus::herb:
* These containers are defined in `<vector>`, `<list>`, and `<deque>`. The sequence containers are contiguously
allocated (e.g., `vector`) or linked lists (e.g., `forward_list`) of elements of their `value_type` (`T`
in the notation used above). A `deque` (pronounced ‘‘deck’’) is a mixture of linked-list and contiguous
allocation.
* **Unless you have a solid reason not to, use a vector**. Note that vector provides operations for
**inserting** and **erasing** (removing) elements, allowing a vector to grow and shrink as needed.
* When inserting and erasing elements of a vector, **elements may be moved** :punch:. In contrast, elements
of a list or an associative container **do not move when new elements are inserted or other elements
are erased.**:punch:

* _**Ordered Associative Containers**_
  - map
  - multimap
  - set
  - multiset
* All these Ordered Associative containers are usually implemented as **balanced binary trees** (usually _red-black trees_). :rose::revolving_hearts:
### Container Representation
* In addition to what is needed to manipulate elements, such a ‘‘handle’’ will
hold an allocator
* For a `vector`, the element data structure is most likely an array:
![pointer](images/1_vector.PNG)
* The `vector` will hold a pointer to an array of elements, the number of elements, and the capacity (the
number of allocated, currently unused slots) or equivalent
* A `list` is most likely represented by a sequence of links pointing to the elements and the number
of elements:
![pointer](images/1_list.PNG)
* A `forward_list` is most likely represented by a sequence of links pointing to the elements:
![pointer](images/1_forward_list.PNG)

### Size and Capacity
**The size is the number of elements in the container; the capacity is the number of elements that a
container can hold before allocating more memory**
* **When changing the size or the capacity**, the elements may be **moved** to new storage locations. That
implies that **iterators** (and pointers and references) to elements may **become invalid** (i.e., point to
the old element locations).
* An iterator to an element of **an associative container** (e.g., a `map`) is only invalidated if the element
to which it points is removed from the container **(`erase()`d)**
* To contrast, an iterator to
an element of a **sequence container** (e.g., a `vector`) is invalidated if the elements are **relocated** (e.g.,
by a `resize()`, `reserve()`, or `push_back()`) or if the element to which it points **is moved** within the container
(e.g., by an `erase()` or `insert()` of an element with a lower index).
* It is tempting to assume that `reserve()` improves performance, but the standard growth strategies
for vector  are so effective that performance is rarely a good reason to use `reserve()`. Instead, **see `reserve()` as a way of increasing the predictability of performance and for _avoiding
invalidation of iterators_**.

### Iterators
* A container can be viewed **as a sequence either in the order defined by the containers iterator** or in
the reverse order.
* For an **associative container**, the **order is based on the containers comparison criterion**
_(by default `<`)_  

|Iterators|description|
|----------|-----------|
|`p=c.end()` |p points to one-past-last element of c|
|`cp=c.cbegin()`| p points to constant first element of c|
|`p=c.cend()` |p points to constant one-past-last element of c|
|`p=c.rbegin()` |p points to first element of reverse sequence of c|
|`p=c.rend()` |p points to one-past-last element of reverse sequence of c|
|`p=c.crbegin()` |p points to constant first element of reverse sequence of c|
|`p=c.crend()`| p points to constant one-past-last element of reverse sequence of c|
* The most common form of iteration over elements is to traverse a container from its beginning to
its end. The simplest way of doing that is by a range-`for`  which implicitly uses `begin()` and
`end()`. For example:
```c++
for (auto& x : v) // implicit use of v.begin() and v.end()
  cout << x << '\n';
```
* When we need to know the position of an element in a container or if we need to refer to more than one element at a time, we use iterators directly.
* **In such cases, `auto` is useful to minimize source
code size and eliminate opportunities for typos.** For example, assuming a random-access iterator:
```c++
for (auto p = v.begin(); p!=end(); ++p) {
  if (p!=v.begin() && ∗(p−1)==∗p)
    cout << "duplicate " << ∗p << '\n';
}
```
* When **we don’t need to modify elements**, `cbegin()` and `cend()` are appropriate. That is, I should have written:
```c++
for (auto p = v.cbegin(); p!=cend(); ++p) { // use const iterators
  if (p!=v.cbegin() && ∗(p−1)==∗p)
    cout << "duplicate " << ∗p << '\n';
}
```

###  _**`vector`**_
The `vector`’s template argument and member types are defined like this:
```c++
template<typename T, typename Allocator = allocator<T>>
class vector {
public:
  using reference = value_type&;
  using const_reference = const value_type&;
  using iterator = /* implementation-defined */;
  using const_iterator = /* implementation-defined */;
  using size_type = /* implementation-defined */;
  using difference_type = /* implementation-defined */;
  using value_type = T;
  using allocator_type = Allocator;
  using pointer = typename allocator_traits<Allocator>::pointer;
  using const_pointer = typename allocator_traits<Allocator>::const_pointer;
  using reverse_iterator = std::reverse_iterator<iterator>;
  using const_reverse_iterator = std::reverse_iterator<const_iterator>;
// ...
};
```

### vector and Growth
Consider the layout of a vector object
![pointer](images/2_vector.PNG)
* The use of both a size (number of elements) and a capacity (the number of available slots for elements
without reallocation) makes growth through `push_back()` reasonably efficient: **there is not an
allocation operation each time we add an element, but only every time we exceed capacity**:punch::heart:


### Different ways to initialize a vector 👊
* **Initializing by pushing values one by one**
  ```c++
  // Create an empty vector
  vector<int> vect;

  vect.push_back(10);
  vect.push_back(20);
  vect.push_back(30);
  ```
* _**Specifying size and initializing all values**_ 🌺 🍀
  ```c++
  int n = 3;
  // Create a vector of size n with
  // all values as 10.
  vector<int> vect(n, 10);

  for (int x : vect)
    cout << x << " ";

  ```

* **Initializing like arrays**
```c++
#include <bits/stdc++.h>
using namespace std;

int main()
{
    vector<int> vect{ 10, 20, 30 };

    for (int x : vect)
        cout << x << " ";

    return 0;
}
```

* **Initializing from another vector**
```c++
// CPP program to initialize a vector from
// another vector.
#include <bits/stdc++.h>
using namespace std;

int main()
{
    vector<int> vect1{ 10, 20, 30 };
    vector<int> vect2(vect1.begin(), vect1.end());

    for (int x : vect2)
        cout << x << " ";

    return 0;
}
```

### How to initialize a 2D vector 👊 👊
*  we can initialize 2D vector of N rows and M column, with a value 0 as below using a **constructor**🌹 💞
```c++
vector<vector<int>> v; // creates an empty two dimensional vector of ints.
```
```c++
vector<vector<int>> v(3); // creates a 3 vector of empty vector
```

```c++
vector<vector<int>> matrix(ROW, vector<int>(COL, default_value));
```


```c++
 //if the default value is not given, it is filled with 0s
vector<vector<int>>matrix(ROW, vector<int>(COL))
```

```c++
#include<bits/stdc++.h>
using namespace std;

int main(){
    int n = 3; //no of rows
    int m = 4;  //no of cols

    // Create a vector containing n
    //vectors of size m.  
    vector<vector<int> > vec( n , vector<int> (m, 0));  

    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++){
            cout<< vec[i][j]<< " ";
        }
        cout<< "\n";
    }

return 0;
}
```

### what is lambda function or lambda expression
A lambda expression, sometimes also referred to as a lambda function or (strictly speaking incorrectly, but colloquially) as a lambda, is a simplified notation _**for defining and using an anonymous function object**_

* This is particularly useful when we want **to pass an operation as an argument** to an algorithm

* In the context of graphical user interfaces (and elsewhere), such operations are often referred to as **callbacks**

### Parts of lambda expression
* A possibly empty _capture list_, specifying what names from the definition environment can be used in the lambda expression’s body, and whether those are copied or accessed by reference. The capture list is delimited by `[]`
* An optional _parameter list_, specifying what arguments the lambda expression requires. The parameter list is delimited by `()`
*  An optional _mutable specifier_, indicating that the lambda expression’s body may modify the state of the lambda (i.e., change the lambda’s copies of variables captured by value)
* An optional _noexcept_ specifier
* An optional _return type_ declaration of the form −> type
* good tutorial at [https://www.youtube.com/watch?v=482weZjwVHY](https://www.youtube.com/watch?v=482weZjwVHY)

### Priority_Queue
* Refer to [THIS EXAMPLE](https://github.com/krishnaramb/goog_prep/tree/master/coding_practice/heap/cplusplus_priority_queue_test) for priority queue and how to use comparators.
* Refer [http://fusharblog.com/3-ways-to-define-comparison-functions-in-cpp/](http://fusharblog.com/3-ways-to-define-comparison-functions-in-cpp/) for different ways to create a comparator

### map
Writing code to look up a name in a list of `(name,number)` pairs is quite tedious. **In addition, a linear search is inefficient for all but the shortest lists**. The standard library offers a search tree (_a redblack tree_) called **map**: 👊 👊

![pointer](images/7_map.PNG)

In other contexts, _**a map is known as an associative array or a dictionary**_ 🌺. **It is implemented as a balanced binary tree** 🌹

**The standard-library map is a container of pairs of values optimized for lookup**. We can use the same initializer as for `vector` and `list`.
```c++
map<string,int> phone_book {
  {"David Hume",123456},
  {"Karl Popper",234567},
  {"Ber trand Ar thur William Russell",345678}
};
```
When indexed by a value of its first type (called the key), a map returns the corresponding value of
the second type (called the value or the mapped type).


```c++
int get_number(const string& s)
{
  return phone_book[s];
}
```
_**The cost of a map lookup is `O(log(n))` where n is the number of elements in the map.**_
