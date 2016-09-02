_Look into the <a href="https://github.com/avishekgurung/javascript/wiki/Chap-4.-Accessories" target="_blank">Accessories</a> for Code-Optimization Theory._

**1. Calculating the length of an array before hand.**

Usual:
```
for(var i=0;i < arr.length; i++) {
}
```
Optimized:
```
for(var i=0, length = arr.length; i < length; i++) {
}
```
Since we are calculating length of an array only once.
**NOTE:** We are preventing the use of Object's attribute.
This method is followed in all frameworks.


**2. Assigning element is faster than push if array size is known.**

Usual:
```
var arr = [];
var size = 100;
for(var i=0;i < size; i++) {
	arr.push(i);
}
```
Optimized:
```
var size = 100;
var arr = Array(size);
for(var i=0; i < size; i++) {
	arr[i] = i;
}
```


**3. Avoid string concatenations by +**

Since Javscript works similar to Java where Strings are considered as mutable sequence of characters. So 
```
var a = "1", var b = "2", var c = a + b; 
```
will allocate a new space. 

Optimized:

Create an array, add the strings into the array and finally join the array.


**4. Switch**

Use Switch inplace of multiple if else.


**5. Find the index in an array**

jQuery code says finding the index of an element by using for loop is faster than using indexOf(). I am not being able to prove though.


**6. Avoid Global Variables**

Global variables are never Garbage Collected. They are Garbage Collected when the page is refreshed, closed, browser exited etc.