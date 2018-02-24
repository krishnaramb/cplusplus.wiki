### Questions
Q1. Write you own version of post and pre-increment function? Please note that for pre-increment: l-value goes in  and l-value comes out while for the post-increment, l-value goes in and r-value comes out.


```C
int post_increment++(int &x)
{
  //l-value comes in , r-value goes output
  int temp = x;
  x = x+1;
  return temp;
}
```

```C
int & pre_increment++(int &x)
{
  //l-value comes in, l-value goes out
  x = x +1;
  return x;
}
```
