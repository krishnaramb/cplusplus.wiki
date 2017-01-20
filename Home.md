#Welcome to the cplusplus wiki!

##rvalue and lvalue
An lvalue (locator value) represents an object that occupies some identifiable location in memory (i.e. has an address).
- r-values: can not be on the lhs of assignment
- r-values: don't have an address
-  l-values: can be on the lhs of assignment
- l-value:  do have an address

      int arr[] = {1, 2};
      int* p = &arr[0];
      *(p + 1) = 10;   // OK: p + 1 is an rvalue, but *(p + 1) is an lvalue