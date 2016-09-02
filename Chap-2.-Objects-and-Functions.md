##Intro
While in many JS tutorials, Objects and Functions are treated as different subjects. But thats a very big mistake. While in many other programming languages they are different but in Javascript they are very very related to one another.

**NOTE:** Functions inside Objects are called 'method'.

**An object can have a primitive data type, it can have another object(child object) or it can have a method.**

Eg.
```
person = {
	age:22,
	address:{
		street:'Park lane',
		pin:734101
	},
	working:function(job){
		console.log('He is working as '+job);
	}
}
```
##Operator of Object: dot(.) and bracket[ ]

We use '.' and '[ ]' operator to assign/access the property of an object. We use '.' when we precisely know the name of the attribute else we use [ ] if the attribute is in variable.
```
var person = {};
person.firstname = 'Avishek';
person['lastname'] = 'Gurung';

console.log(person['firstname']);
console.log(person.lastname);
```
Difference between '.' and '[ ]'?
If the property of the object is stored in a variable then we have to use '[ ]' and not '.', to assign/fetch the property of the object. Eg.
```
var attr = 'firstname';
console.log(person[attr]); //works
console.log(person.attr); //does not work
```
**NOTE:** JSON expects all the keys to be in double quotes, not single quotes also.


##FUNCTIONS
This is the most fundamental and important concept. We need to have this mental modal of function to be expert.

**CONCEPT**

In Javascript, **FUNCTIONS are OBJECTS.** And the functions are **first class functions**, meaning, **we can do anything to a function as we can do to a primitive data type, like assigning them to variables, passing them as parameter to another function.** First class function change the way we program.

Just like any other JS object, function resides in a memory. It has all the properties of normal object and some other special properties too. Since its an object, so we can attach primitive data type, object and function to a function.

A function can have a name or it can be anonymous(without any name). Since function is an object that can have many attributes, so the function content that we write, can just be assumed as one of the attributes/properties of the object which is invocable when we call the name of the function with parenthesis.

Eg.
```
function greet(){
console.log('hi');
}	
```
**NOTE:** typeof(greet); // function

Since, 'greet' is actually an object so expressions like greet.language='English' is allowed.

FYI: greet.name// greet

Since, we read that the function is actually an object so we can pass a function as a parameter to another function as shown below:

Eg 1.
```
function greet(){
	console.log('Hellow World');
}
greet.language = 'English';

function util(a){
	a();
	console.log(a.language);
}

util(greet);
```
OUTPUT:
```
Hellow World
English
```
Eg 2.
```
function util(a){
	a();
}

util(function(){
	console.log('Hellow World');
});	
```
OUTPUT:
```
Hellow World
```
Exp: Since function is an object so we are passing it as a parameter to another function (*and we are not invoking it). Now in another function, its parameter 'a' points to the function, so we invoke it by calling the name 'a' with parenthesis.

Note the difference:
```
function printer(x){
	console.log(x);
}

printer(function(){
	return 1;
})

printer((function(){
	return 1;
})())
```
In first case, we are passing a function that has not been called. Hence it prints the body of the function. In next case, we are invoking and passing the result of the function.

**NOTE:**

FUNCTION STATEMENT
```
function x(){
	console.log('x');
}
```
FUNCTION EXPRESSION
```
var x = function(){
	console.log('x');
}	
```

##BY VALUE vs BY REFERENCE	
All primitive data type works 'by value' and objects/array works 'by reference'. Now lets understand the concept of 'by value' and 'by reference' with the help of an example.

**BY VALUE (immutable)**
```
var a = 1;
var b = a;
a = 2;
console.log(a);
console.log(b);
```
Here, the first line allocates a memory for 'a' and stores the value of 'a' in that memory address.
a -------> 1 (0xb123)

Now the expression : var b = a, allocates a new memory address, copies the value of 'a' into that memory address and makes 'b' point to it.
b -------> 1 (0xb125)

**NOTE:** The memory addresses are different.

So 'a' and 'b' have same values but are pointing to different memory addresses. Hence, changing one variable does not affect the other. This is what is **by value**. Hence, the output of the above code is:
```
2
1
```

**BY REFERENCE (mutable)**
```
var a = {name:'Avishek'};
var b = a;
a.name = 'Gurung';
console.log(a.name);
console.log(b.name);
```
Here, the first line allocates a memory for 'a' and stores the value of 'a' in that memory address.
a -------> {name:'Avishek'} (0xb123)

Now the expression : var b = a, does not allocate a new memory address for b but makes b point to the same address as a is pointing.
b -------> {name:'Avishek'} (0xb123)	

**NOTE:** The memory addresses are same.

So 'a' and 'b' have same values and are pointing to the same memory address. Hence changing one variable changes the other variable. This is what is by 'by reference'. Hence, the output of the above code is:
```
Gurung
Gurung
```
This is how it works when we call function too. Passing primitive data types to the function is 'call by value' and by object is 'call by reference'.

**Logical:**
Think logically. We know that primitive data types hold only single value. They occupy less space like 4bytes etc. So everytime, we have statements like a = b, b = c, then we can afford to allocate new memory for all these primitive data types.

But incase of array and objects, they are dynamic. They can keep on growing, like an object can have 1000 properties, an array can have one lakh elements. So like primitive data type, everytime, if we start assigning new memory space when we encounter statements like arr = brr, crr = arr, then we need huge memory. So to avoid this, we have a concept of reference.

Example - call by value.	
```
function change(arg){
	arg = 2;
}

var a = 1;
change(a);
console.log(a);
```

Example -  call by reference.
```
function change(arg){
	arg.name = 'No name';
}

var person = {name:'Avishek'};
change(person);
console.log(person.name);	
```

##THE 'THIS'	
When a function is invoked, an execution context of that function creates a variable called 'this' that points to an object. This object can be different. This could be pretty illogical, but just memorise the scope of 'this'.

1. **Global functions:**
	In global functions, the 'this' always points to the window object.

2. **method of an object: **
	In method of an object, the 'this' variable always points to the current object.

3. **method inside method of an object:**
	If there are any method inside the method of an object, then the 'this'	points to the window object.
```
	var person = {
		util:function(){
			console.log(this); //object
			function a(){
				console.log(this); //window
			}
		}
	}
```

##ARRAY:
Array is just the list of everything. 
Eg:
```
var arr = [false,undefined,null,'Hellow',1,1.23,function (){console.log('called function')},{name:'Avishek'}];
arr[6](); //calls the method
```
**Array works by reference and not by value.**


##ARGUMENTS
We know that a function can accept number of arguments. In every function, the keyword 'arguments' represents a list of parameters passed to the function. But these 'arguments' are not arrays. It has few features of array but it is not an array.

Like we cannot use pop() with arguments. We can find its length and fetch element based on index. Soon 'arguments' will be deprecated in JS and the concept of 'var args' (num...) that we have in Java will come soon in ES6.

**NOTE:** There is no concept of function overloading in Javascript.

**DANGER: Automatic semicolon insertion**
While coding Javascript, the semicolon is not necessary. Its not because, the language does not need semicolon but because the syntax parser reads every line of code and if the semicolon is not there at the end of the line then it inserts it. 

But this can cause a major error incase of return statement as below:
```
function x(){
	return 
	{
		name:'Avishek'
	}
}
```
In the above code, when the syntax parser finds the return statement and a new line character after return, it inserts the semicolon thus terminating the statement and not returning the object (it returns undefined). This automatic semicolon insertion has the biggest disadvantage in this case.


##Self invoking function (Immediately Invoking)
These are the functions that can be invoked themselves. We find lot of this kind of code in frameworks. Check the syntax properly.

1. Self invoking function without any parameter.
```
(function(){
	console.log('my function 1');
})()
```

2. Self invoking function with parameter assigned to a variable.
```
var fullname = (function(name){
	return name+" Gurung";
})('Avishek');
console.log(fullname);
```
Highly used in **Javascript MODULE Design Patterns.**

##CLOSURES
**NOTE:** Closure does not mean writing function inside another function.

Lets understand JS closures with the help of an example.
```
function greet(message){
	return function(name){
		console.log(message+" "+name);
	}
}	
```
So we have a function called 'greet' that takes the parameter 'message' and returns another function which is anonymous but takes the parameter 'name'.

Now greet('Hellow') will return me a function. Now to invoke this returned function we can do like
```
greet('Hellow')('Avishek'); // Hellow Avishek
```
But its not so simple as it looks, something unusal is happening which we need to understand. So lets code line by line.
```
var result = greet('Hellow');
result('Avishek'); // Hellow Avishek
```
Now when greet('Hellow') was called, greet() was invoked with a local variable 'Hellow'. Once the execution is completed, its execution context is popped out from the stack. 

But the unusal thing here is that, the local variable 'Hellow' of a function greet() is available to another function result(). This is possible because of closures.

Explanation:
	1. Global Execution context is created and pushed in Execution Stack.
	2. var result = greet('Hellow'), creates EC of greet storing the variable 'hellow'. Once this line is complete, EC of greet is removed from the stack.
	3. result('Avishek'); creates EC of 'result' and stored in stack. Now it encounters a line console.log(message+" "+name); The variable 'name' is already there BUT the 'message' is not present. This is when closure comes into play. Even though, the EC of 'greet' was removed, it remains in the memory so that 'result' can refer to it anytime. So scope chaining happens here, and it looks to its outer lexical environment for the variable 'message', finds it and consoles it. **This phenomenon is called closure.**

So this is unusual and special property. We can see how the variable 'message' is not made global yet it is accessible(or shared) to another method 'result'. 

**We see that the data is shared yet protected from other programs.**


One very common but very conceptual program can be explained. 
```
function buildFunctions(){
	var arr = [];
	for (var i=0;i<3;i++) {
		arr[i] = function(){
			console.log(i);
		}
	}
	return arr;
}

var result = buildFunctions();
result[0]();
result[1]();
result[2]();
```
What out do you expect?
```
0
1
2
```
What is the real output?
```
3
3
3
```
**Explanation:**

1. GEC is created. Memory for buildFunctions is stored, memory for result is stored(undefined). Now line by line execution of global script takes place.

2. var result = buildFunctions(); On this line, buildFunctions is invoked. So EC of buildFunctions is created. Memory for arr and i is allocated with undefined, as we see that these two variables are declared.

Now line by line execution of buildFunctions() is started.

*** Now we iterate through an array, and for every index, WE ARE STORING THE BODY OF A FUNCTION but NOT INVOKING THE FUNCTION. So every array element will have like 'function(){console.log(i)}'
The iteration goes on and when the value of i reaches 3, the loop ends. 

Once the buildFunctions method is completed, an array is returned. Each element of this array is a function. And then EC of this function is popped out from stack

3. Now the real stuff comes into play. The statement result[0]() is called, which has a body 'console.log(i)'. Now since the EC of buildFunctions is already removed from stack but it still is stored in memory since it will be referred by the inner function. So this inner function looks for the variable i now which has attained the value 3. Hence it prints '3'. And this happens for all the remaining two functions too.

Meaning:
When result[0]() is invoked, its body 'console.log(i)' is invoked. Now it looks for var i which is not present in its EC.So it looks up, and fetches 3. The fact that i of its parent function is still present in memory is what is closure.


This is how closure is used in this example. 

But how should we modify the above function if we want the result as we expected. We know that the body of the function was assigned to array elements. But we need to invoke the inner function and then assign it to the array element. So this is the modification.
```
function buildFunctions(){
	var arr = [];
	for (i=0;i<3;i++) {
		arr[i] = (function(i){
			return function(){
				console.log(i);
			}
		})(i);
	}
	return arr;
}

var result = buildFunctions();
result[0]();
result[1]();
result[2]();
```

##CALLBACK FUNCTION
Its a function that we pass to another function such that this callback function gets executed once the another function has finished executing.
```
Eg. setTimeout(function(){
	console.log('Finished Interval');
},3000);
```
Here setTimeout is a function that is being invoked. But we pass another function saying that once the time of 3000 ms is over, invoke our callback().

Likewise, we use it in jQuery too.
```
$('button').click(function(){
	console.log('Button clicked');
});
```
Here, click() is function but we pass another function to get invoked once the click() function is over.

Say we have method in server called 'setName' that updates/sets the name of a person. Once the method execution is over, we need to have a callback which will get executed and contains an appropiate result like, whether setting the name was successful or not. Since the method is in server, we assume that there is some time delay in fetching the result from this method 'setName'. 

Lets mimick this concept in our JS code using callback.

In any JS file, write our server code. We assume that we are calling our server.
```
function setName(name,my_callback){
	delay(3);
	err = null;
	res = null;
	if (!name){
		err = {
			code:'101',
			message:'The parameter name was empty/null/undefined'
		}
	}
	if(typeof name !== 'string') {
		err = {
			code:'102',
			message:'The parameter name was not given as string'
		}
	}
	res = true;
	my_callback(err,res);
}

//simply delaying by given seconds
function delay(sec){
	var dd = new Date().getTime() + (sec*1000);
	while (new Date() < dd){

	}
}
```

Now from the browser console, start calling this server code:

1. Lets pass CORRECT information
```
setName('Avishek',function(err,res){
  if(err){
    console.log('Error Occurred');
    console.log('Error Code: '+err.code);
    console.log('Message: '+err.message);
  }
  else{
    alert('Name successfully update');
  }
})
```
2. Lets pass NO information
```
setName(null,function(err,res){
  if(err){
    console.log('Error Occurred');
    console.log('Error Code: '+err.code);
    console.log('Message: '+err.message);
  }
  else{
    alert('Name successfully update');
  }
})
```

3. Lets pass WRONG information
```
setName(123,function(err,res){
  if(err){
    console.log('Error Occurred');
    console.log('Error Code: '+err.code);
    console.log('Message: '+err.message);
  }
  else{
    alert('Name successfully update');
  }
})
```
This is exactly what Node Js, Meteor Js and other framework does using callback.


##BIND(), CALL() and APPLY()

All these three functions has got to do with 'this'. We know that a function is an Object and every function has a variable 'this', which points to some Object (as already discussed). So the primary use of these three functions is to change the context of 'this' but we shall see some cool secondary features too. And every function has an access to call(),apply() and bind().

Lets say we have function called and an object as follows:
```
function greet(message){
	console.log(message+ ' ' + this.name);
}

var person = {
	name: 'Avishek'
}
```

**bind():**

Binding a function with an object returns a copy of a function such that this returned function's 'this' will now point to the object.
```
var res = greet.bind(person);
res('Hellow');

OR
greet.bind(person)('Hellow'); //invoking it right there
```

**call():**

We see that bind() gives us the copy but does not invoke the function, but call invokes a function.
```
greet.call(person,'Hi');
```

**apply():**

It is same as call just that we give parameters to the function as an array.
greet.apply(person,['Mr']);


Applications:

1. **Function borrowing:**
```
We can borrow function of one object and use it.
var person = {
	name:'Avishek',
	greet:function(message){
		console.log(message + ' ' + this.name);
	}
}

var car = {
	name: 'Honda City'
}

person.greet('Hellow');
person.greet.call(car,'This is your car: ')	
```
2. **Function Currying.**
While passing parameters to call and apply is straight forward, but passing parameters to bind has different effect. We know that bind() just gives a copy of a function but does not invoke it. But if we give parameters when using bind then it makes that parameter value permanent.
```
var multiply = function(x,y){
	return x*y;
}

var multipleByTwo = multiply.bind(this,2);
console.log(multipleByTwo(9));
var multipleByThree = multiply.bind(this,3);
console.log(multipleByThree(5))	
```
Here there is no significance of 'this'. Here bind just keeps the first parameter as '2'. Calling the method like this: multiply.bind(this,2,3); will always keep the value of x and y as 2 and 3. So any other parameters if we pass will be an additional parameter.
		

##FUNCTIONAL PROGRAMMING:
The fact that Javascript considers functions as first class functions allows us to use functional programming approach, which is very strong concept and are used in many frameworks like _underscore.

Lets take one simple example.
Say I have an array and I want to create another array which is twice as that of the first array, we also want another array, which gives all the set of even numbers. By functional programming approach, the code is pretty less and resuable.
```
var arr = [1,2,3,4,5,6,7,8,9,10];
function map(arr,fn){ //generic function
	var newArr = [];
	for (var i=0;i<arr.length;i++){
		var res = fn(arr[i]);
		if(res){
			newArr.push(res);
		}
	}
	return newArr;
}

//create an array whose elements are twice of arr
var doubleNumbers = map(arr,function(i){
	return 2*i;
});

//filter only even numbers and keep as null
var evenNumbers = map(arr,function(i){
	return i%2 === 0 ? i : null;
});

console.log(doubleNumbers);
console.log(evenNumbers);
```
Likewise, say we have an array of objects and we need to perform some search, we can do it as follows:
```
var arr = [{name:'Avishek',rank:3},{name:'Nikhil',rank:5},{name:'Gautam',rank:2}];
function util(arr,element,fn){
	var result = null;
	for(var i=0;i<arr.length;i++){
		var res = fn(arr[i],element);
		if(res){
			result = res;
		}
	}
	return result;
}

var searchName = util(arr,'Avishek',function(obj,name){
	return obj.name === name ? obj : null;
});

var searchRank = util(arr,2,function(obj,rank){
	return obj.rank === rank ? obj:null;
});

console.log(searchName);
console.log(searchRank);
```
The example of framework that uses lot of functional programming is UNDERSCORE.JS, lodash.js


