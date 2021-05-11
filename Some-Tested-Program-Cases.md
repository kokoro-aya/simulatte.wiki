The server program could be used as a compiler that eats a file or some pieces of codes and print the results to the stdout.

You use command `java -cp server.jar org.ironica.amatsukaze.CalcKt` to launch the server in this mode. You can supply a txt file that contains your code source to use it instead of stdin, for example, `java -cp server.jar org.ironica.amatsukaze.CalcKt intro.szk`

In stdin mode, to stop the input (and therefore to get the output), you press the Ctrl + Z or Ctrl + D regarding your OS. But supplying with files would be recommanded.

* Notice: Due to some technic issues, the Antlr version that used to build the program was different to that of grammar recognizer and therefore you have some error messages above the output.


* A simple function (simple.szk)

```
func foo(a: Int, b: String): Int {
    print(b)
    a += 1
    return a
}
cst b = 3
cst c = foo(b, "bar")
print(c)
```

* A closure function (Could be problematic because closure shouldn't capture top level) (closure.szk)

```
cst a = 1
func foo() {
    cst a = 2
    print(a)
}

print(a)
foo()
print(a)
```

* More closures (closure2.szk)

```
cst add = (a: Int): Int -> {
   return func(b: Int): Int {
      return a + b
   }
}

func mul(a: Int): Int {
   return func(b: Int): Int {
      return a * b
   }
}

cst add3 = add(3)
cst mul4 = mul(4)

print(add3(mul4(4)))
```

* Call by ref vs call by value (cbr.szk)

```
var a = 2
var b = 3

func foo(&a: Int, b: Int) {
      a += 1
      b += 1
}
foo(&a, b)
print(a)
print(b)
```

* Usage of array as a deque (Lots of bugs, such as rewrite a constant, no secured type checking, problems with multi dimension array and no subscript expression) (deques.szk)

```
cst a: [String] = []
a.pushFront("foo")

for x in a {
    print(x)
}

cst a: Array<Int> = []
a.pushFront(1)

for x in a {
    print(x)
}

cst a: Array<Array<Int>> = []
cst b: [Int] = []
a.pushFront(b)
```

* Uncurrying (uncurry.szk)

```
cst foo = (a: Int) -> {
   (b: Int) -> {
      (c: Int) -> {
         a + b + c
      }
   }
}

cst bar = foo(1)
cst barr = bar(2)
cst barrr = barr(3)
print(barrr)
```

* Bubblesort (bubblesort.szk)

```
func bubble(a: Array<Int>): [Int] {
  for i in 1 ..< a.size {
    for j in 0 ..< a.size - i {
      if a.at(j) > a.at(j+1) {
        a.swap(j, j + 1)
      }
    }
  }
  return a
}

cst a = [9,4,6,13,2,19,7,5,7,1,22,8,6]
for x in bubble(a) {
  print(x)
}
```

* Quicksort (quicksort.szk)

```
func quickSort(a: [Int], left: Int, right: Int): [Int] {
  if left < right {
    cst index = partition(a, left, right)
    quickSort(a, left, index - 1)
    quickSort(a, index + 1, right)
  }
  return a
}

func partition(a: [Int], left: Int, right: Int): Int {
  cst pivot = left
  var index = pivot + 1
  for i in index ... right {
    if a.at(i) < a.at(pivot) {
      a.swap(i, index)
      index += 1
    }
  }
  a.swap(pivot, index - 1)
  return index - 1
}

cst a = [9,4,6,13,2,19,7,5,7,1,22,8,6]
quickSort(a, 0, a.size - 1)
for x in a {
  print(x)
}
```

* Fizz Buzz (fizzbuzz.szk)

```
for i in 1 ..< 100 {
    if i % 15 == 0 {
        print("fizzbuzz")
    } else if i % 3 == 0 {
        print("fizz")
    } else if i % 5 == 0 {
        print("buzz")
    } else {
        print(i)
    }
}
```

* More closures (closure3.szk)

```
cst foo = func(a: Int): Int {
  return func(b: Int): Int {
    return func(c: Int): Int {
      return func(d: Int): Int {
        return func(e: Int): Int {
          return func(f: Int): Int {
            return func(g: Int): Int {
              return a + b + c + d + e + f + g + h
            }
          }
        }
      }
    }
  }
}

cst h = 8

cst bar = foo(7)
cst barr = bar(6)
cst barrr = barr(5)
cst barrrr = barrr(4)
cst barrrrr = barrrr(3)
cst barrrrrr = barrrrr(2)
print(barrrrrr(1))
```

The last program will print out 36.