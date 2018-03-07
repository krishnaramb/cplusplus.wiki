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
