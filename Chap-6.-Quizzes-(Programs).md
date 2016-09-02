**1. What is the output?**
```
var person = {
	name:'Avishek',
	age:23
}

Object.prototype.hands = 2;

for(var key in person) {
	console.log(key);
}
```
Output:
```
name
age
hands
```
Reason: person.__proto__ points to global Object(). So foreach loops fetches
the attributes of Object too. We can prevent this by using, hasOwnProperty method.


**2. What is the output?**
```
var y  = 1;
if(function f(){}) {
	y = typeof(f) + y;
}
console.log(y);
```
This example holds many concepts together. The condition inside the if statement is always evaulated using eval(). Now eval(function f(){}) gives me a body of a function as string. So, the control enters inside the loop. Now when it evaluates type(f), it gives me undefined since 'f' does not exists. And since, we are using typeof so it does not throw an error too. Hence the output will be "undefined1".


**3. Implement a function**


mul(2)(3)(4) = 24 and mul(4)(3)(4) = 48
```
function mul(m) {
	return function (n) {
		return function(o) {
			return m * n * o;
		}
	}
}
```
Concept of closure implemented.	

**4.Empty this array** 	

```
var arrayList =  ['a','b','c','d','e','f'];
```
Answers:
```
arrayList = [];
```
```
var length = arr.length;
for(var i=0;i<length;i++) {
	arr.pop();
}
```
```
arr.splice(0,arr.length);
Syntax: splice(where, how many to delete, addElement1,addElement2);
```
```
arr.length = 0;
```
```
while(arr.length) {
	arr.pop();
}
```

**5. What is the output?**
```
var arr =  ['a','b','c','d','e','f'];
for(var i=0;i<arr.length;i++) {
	console.log(arr.pop());
}
```
The for loop runs until and unless the value of i is less than the length of an array. But remember the length of an array is changing dynamically. Hence:
```

i 		arr.length		output
0		6				f
1		5				e
2		4				d
3		3				loop ends
```
So such code can have a solution:
```
while(arr.length) {
	console.log(arr.pop());
}
```

**6. Check if a given object is an array or not.**
```
arr.constructor.toString().toLowerCase().indexOf('array') !== -1
```
OR
```
toString.call(arr) === '[object Array]'
```

**7. What is the output?**
```
var output = (function(x){
    delete x;
    return x;
  })(0);

console.log(output);
```
The delete operator is used to delete the attribute of an object. But since, we are using it on local variable so it will have no effect. As a return, output will be 0.

Likewise, this code will give us undefined.
```
var x = { foo : 1};
var output = (function(){
    delete x.foo;
    return x.foo;
})();

console.log(output);
```

**8. What is the output?**
```
var bar = true;
console.log(bar + 0);   
console.log(bar + "xyz");  
console.log(bar + true);  
console.log(bar + false);
```
Output:
```
1
truexyz
2
1
```

**9. What is the output?**
```
var z = 1, y = z = typeof y;
console.log(y); 
```
For assignment operator, the associativity is from right to left. So typeof(y) will be evaluated first which will come as 'undefined'. Then it gets assigned to z and then to y. Hence the output will be 'undefined'.

**10. What is the output?**	
```
var foo = function bar(){ return 12; };
typeof bar();

//The function bar is undefined.
```
**11. What is the output?**
```
function test () {
	return 2;
}

typeof(test());
```
The output is "number" since, we are looking at the typeof of variable that is returned by the function.


**12. What is the output?**
```
var salary = "1000$";
(function () {
 console.log(salary);
 var salary = "5000$";
 console.log(salary);
})();
```
Output
```
undefined
5000$
```

**13. Find the number of attributes in an object:**
```
var obj = {
	name:"Sam",
	age:12,
	school:"West Point"
}

Object.keys(obj).length;
//We see can pluck only the keys from an object.
```

**14. What is the output?**
```
var foo = function foo() {
    console.log(foo === foo);  
};
foo();
```
Output: 
```
true
```

**15. What is the output?** 
```
var myObject = {
foo: "bar",
func: function() {
var self = this;
        console.log("outer func:  this.foo = " + this.foo);
        console.log("outer func:  self.foo = " + self.foo);
        (function() {
            console.log("inner func:  this.foo = " + this.foo);
            console.log("inner func:  self.foo = " + self.foo);
        }());
    }
};
myObject.func();
```
Output:
```
bar
bar
undefined
bar
```

**16.Discuss possible ways to write a function isInteger(x) that determines if x is an integer.**
```
function isInteger(x) {
	return x === Math.ceil(x);
}

function isInteger(x) {
	return x === Math.floor(x);
}

function isInteger(x) {
	return x === Math.round(x);
}
```