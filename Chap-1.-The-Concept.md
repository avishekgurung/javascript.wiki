Don't immitate, understand!

## Terminologies
**Syntax Parser:** A program that reads our Javascript code and determines what it does and if the grammer(syntax) of our code is correct or not.

**Lexical Environments:** of anything in a code means where it sits and what surrounds it physically.

Eg 1.
```
function hello(){
	var a = 'Hellow World';
}
```    
Here we can see that a variable 'a' sits inside a function called 'hello'.

Eg 2.
```
function a(){
    function b(){

    }
}
```
Here function b() sits inside function a()

Eg 3.
```
function a(){

}

function b(){
	a()
}
```
Here a() is just being called inside b() and a() does not sit inside b() physically.

**Execution Context:** While we can have many lexical environments in our program, but the one that is currently running is managed by the Execution Context. It can contain things more than what we have written in our program since our program is translated or processed by other programs.

_So Execution Context is a wrapper around the lexical environment that is currently running._

## Object ~ Name Value Pairs
Objects are very important in Javascript. But before that lets learn what is meant by 'name value pairs'. It means that a name is being mapped to a UNIQUE value which in turn means that at any given Execution Context, that name can have only ONE value. 

Eg, address = '7th Main'; is a name value pair.

Similary 'name value pair' is used in Object. **While other programming languages might have more complex meaning of Object but in Javascript, an Object is simply 'a collection of name value pair'.** Now a value can be another(nested) 'name value pair' and so on. 

Eg,
```
Address:{
	Street:'Main',
	Number:100,
	Apartment:{
		Floor:3,
		Number:301
	}
}
```
At its core this is what, is Object in Javascript, no need to think more than this about Object in Javascript.

**NOTE:** The key of an object can be anything. But if we keep it as an object, then everytime will always be a string [object Object] as key. Try urself keeping keys as different data types.

**NOTE:** Object keeps any key as string. 
Eg. 
```
var obj = {12:"Integer"};
``` 
Here obj["12"] or obj[12] gives "Hellow".

##Global Environment and Global Object	
We know that whenever our Javascript code runs, then it runs inside an execution context. Now the base or parent of all execution context is the Global Execution Context. This Global Execution Context creates two things for us:

1. Global Object
2. A special variable called 'this'

These two things are created by Javascript Engine for us.

Now when we are using Javascript in a browser, the Global Object is a 'window' object. So if we have a blank JS file and just console 'window' then we get an Object. Likewise, if we console 'this', it also gives us an Object.

At Global level, Global Object is equal to 'this'.

**NOTE:** When we say Global in JS, it simply means 'NOT INSIDE A FUNCTION'

Eg:
```
var a = 'Hellow World';
function b(){

}
```

We created a variable 'a' and an empty function 'b'. Since they are not sitting inside a function, hence they are global so they will be part of a global object(window). So if we check 'window', then we can see these variable and function being attached to 'window' object.

##JAVASCRIPT HOISTING
Often, the articles in the internet define JS hoisting as moving the code declaration at the beginning of the scope(script or method). But its pretty different. Lets understand through examples.

Ex 1.
```
console.log(a);
b();

var a = 'Hellow World';
function b(){
	console.log('Called b');
}	
```
In other programming languages, this code will give an error as we are calling a variable and method, before declaration. But thats not the case in Javascript. The output of the above code is :
```
undefined
Called b
```
The output can be explained by what is called a Javascript Hoisting. For the above code, when execution context is created , a memory will be allocated for the variables and function. So the EC scans the code and whenever it finds a variable or function declaration, a memory is allocated for them.

NOTE: A variable declaration is done with keyword 'var', like:
```
var x;
OR
var x = 'SOME VALUE';
```
A function declaration is like,
```
function b(){

}
```
The statement
```
var b = function(){

}
```
is a variable declaration and not a function declaration (function expression).

But there is a little difference when allocation is done for variable and function. For function, the whole of its content is stored in the memory but for variable only a memory is reserved and its value is not assigned to this memory. Because, value of a variable changes in a program but that of function does not change.

After all this, LINE BY LINE execution of code takes place.Hence when it comes to first line, 'undefined' is consoled since its value is not yet known. In the second line, since the whole body of function is stored, so the content of the function is printed.

Now lets see the same code with little difference.
```
console.log(a);
b();

a = 'Hellow World';
function b(){
	console.log('Called b');
}
```
	The output is an error : ```'a is not defined'.```

Reason: When the memory is allocated for this code before the code is run, it does not find the line where the variable 'a' is declared. (Please remember a = 'Hellow World' is assigning the value to variable not the declaration. Declaration is done with keyword 'var'). So in the first line, it encounters a line which wants to print the value of 'a'. But the memory for 'a' is not present, it throws an error, 'a is not defined'.

Now lets see the same example with small change :)
REF 1.
```
var a = 'Hellow World';
var b = function(){
	console.log('Called b');
}

console.log(a);
b();
```
This code gives the proper output as :
```
Hellow World
Called b
```

Now what does this code give?
```
console.log(a);
b();

var a = 'Hellow World';
var b = function(){
	console.log('Called b');
}
```
Output:
```
Undefined
Error: b is not a function
```
Explanation: When Execution Context for this code is created, it finds two variables with the name 'a' and 'b' and allocates space for them. Now when first line of code gets executed, as explained above it gives 'undefined'. But in the second line, we have 'b()'. BUT, the memory has been assigned, considering b as a variable. So when we try to call it as a function, it throws an error 'b is not a function'

But why does the code in REF 1 works fine, since here too when EC is being created, a memory for variable is allocated for both a and b? The answer is, 'yes', in beginning when EC is created, a space will be allocated in memory considering them to be a variable. But once the line by line execution starts, variable b is assigned a function, thus making variable b to be called as a function. Hence justified!


So the best way to code is to keep aside this hoisting and always define variables before being used.

Same concept of Hoisting is being followed when above such codes are present inside function.

Test Ex:
```
console.log(a)
b()

function b(){
	console.log(a)
	console.log('called b');
}

var a = 'hellow World';
```
OUTPUT:
```
undefined
undefined
called b
```
This will be more clear when we learn Scope Chain

##UNDEFINED in JS
Example 1:
```
console.log(a); //Error a is not defined
```
Example 2:
```
var a;
console.log(a); //undefined
```
Here we see that the first example gives error where 'a is not defined' and the second example gives the value of a as 'undefined'.

**'undefined'	is actually a special value which the JS engine assigns to a variable when a variable is created in a memory.** In example 2, when the Execution Context is created for the code, it finds the statement 'var a;' so it reserves the memory for 'a' and keeps its value as 'undefined'. 

**NOTE:** The typeof undefined is 'undefined'.

**NOTE:** Its a bad practice to assign 'undefined' to a variable by a programmer. Not doing so, will help us a lot in debugging because, while debugging if we come across a variable whose value is undefined then we will know that our program has not changed the value of its variable, hence we can conclude that the execution did not reach that variable. But if we start assigning undefined to variables then we will never know whether it was our program that changed the value of a variable or was the value, as it was from the creation of the Execution Context.

**NOTE:** Single Threaded: One command at a time. Synchronous: One at a time. (One line of code being executed at a time). Javascript is single threaded synchronous on its behaviour.

##FUNCTION INVOCATION AND EXECUTION STACK**
**So far, we know that when we run a JS code, first a Global Execution Context is created that does some memory allocation and then the code is run line by line. Whenever we INVOKE any function, the Execution Context for that function is created, memory allocation is done and then the code within that function is run line by line.** Lets demonstrate with the help of a simple but important example.
```
function b(){

}	

function a(){
	b();
}
	
a();
```
Now this is a very simple code and we know what and how invocation happens here. But lets dive deep.

When the above code is first run, a Global Execution Context is created during which memory allocation for methods a and b takes place. After that each line of code is run one by one. We have an Execution Stack where the execution context are present and the one present at the top of the stack is the one currently running.

1. So first a Global Execution context is placed in a Execution Stack.
```
+--------------------------+
| global execution context |
+--------------------------+
```
2. Now when the Global Execution context reaches the line a(), an execution context for method a() is created and added into Execution Stack. So during creation, all the methods and variable declared inside 'a' is allocated in memory space. Once done, it starts executing the code of a() line after line.
```
+---------------------------+
| a() execution context 	|
+---------------------------+
+---------------------------+
| global execution context 	|
+---------------------------+ 	
```
Here method a() is at the top of the execution stack hence execution context of a is running.

3. Now when, a() is being executed, it comes across the line where a method 'b' is invoked. i.e. b()

So now, execution context of 'b' is created and inserted into execution stack.
As usual, if any variables or methods are declared inside 'b', then their memories are allocated. 
```
+---------------------------+
| b() execution context 	|
+---------------------------+
+---------------------------+
| a() execution context 	|
+---------------------------+
+---------------------------+
| global execution context 	|
+---------------------------+
```
After memory allocation, every line of code is executed one at a time. When all the lines of code of b() are executed, then execution context of b is popped out from stack.
```
+---------------------------+
| a() execution context 	|
+---------------------------+
+---------------------------+
| global execution context 	|
+---------------------------+
```
After that, the remaining lines of a() gets executed, once completed, execution context of a is out of the stack. 
```
+---------------------------+
| global execution context 	|
+---------------------------+
```
Then the remaining lines of the global script will be executed. Once done, global execution context is out of the stack. And the program execution is OVER.
```
+---------------------------+
| 						 	|
+---------------------------+
```

**NOTE:** This context is very important to have in mind for a mental modal. So lets quickly understand what happens here:
```
function a(){
	b();
	var c;
}

function b(){
	var d;
}

a();
var d;
```
1. GEC created. Memory allocated for a,b and d. GEC pushed to stack.
2. Script code runs calling a()
3. EC of 'a' created. Memory allocated for c. EC of 'a' pushed in stack.
4. Code of 'a' executed calling b.
5. EC of 'b' created. Memory allocated for d. EC of 'b' pushed in stack.
6. Code of b executed. EC of 'b' popped.
7. Code of 'a' executed. EC of 'a' popped.
8. Code of script executed. GEC popped.

Try this example as an exercise by creating the Execution Stack Model:
```
function a(){
	console.log(x);
	b();
	var x;
}

function b(){
	var y = 'Avishek';
	console.log(y);
}

var z = 'Mu';
a()
console.log(z);
console.log(v);
var v = 'mv';
```

**Flow:**

1. Execution Context created and put in stack.
1. Memory allocated for variables and function.
1. Line by line execution.
1. Execution Context removed from the stack.

##FUNCTION, CONTEXT and VARIABLE ENVIRONMENTS
Variable Environment is the place where variable lives. Here we will see the scope of a variable inside a function. Lets learn through example:
```
function b(){
	var myvar;
	console.log(myvar);
}

function a(){
	var myvar = 2;
	console.log(myvar);
	b();
}

var myvar = 1;
console.log(myvar);
a();
console.log(myvar);
```
OUTPUT:
```
1
2
undefined
1
```
Here, we will see how the memory allocation is done for the VARIABLES only.

1. First Global Execution Context is created and pushed in stack. 
```
+-----------------------------------+
| global execution context 	 myvar=1|
+-----------------------------------+
```

2. Execution Context of 'a' is created and its variable is allocated memory.
```
+-----------------------------------+
| a's execution context 	 myvar=2|
+-----------------------------------+
+-----------------------------------+
| global execution context 	 myvar=1|
+-----------------------------------+
```
3. Execution context of 'b' is created and its variable is allocated memory.
```
+-------------------------------------------+
| b's execution context 	 myvar=undefined|
+-------------------------------------------+
+-----------------------------------+
| a's execution context 	 myvar=2|
+-----------------------------------+
+-----------------------------------+
| global execution context 	 myvar=1|
+-----------------------------------+
```
So we see where is the scope of the variable myvar.

##THE SCOPE CHAIN	
So far we have seen how execution context is created, stored in execution stack and how execution context runs in an order depending upon how they are inserted into the stack.

Lets learn scope chain by an example:
```
function a(){
	console.log(myvar);
}

function b(){
	var myvar = 2;
	a();
}

var myvar = 1;
b();
```
The output is
```
1
```
The output of the above program is 1. But how? The phenomenon is called scope chain. The concept of LEXICAL environment comes into play here. Whenever a function does not find a variable in its execution context, it searches for the variable in its outer execution context (Not the stack here). So the concept is pretty simple. In the above example, even though a() is called from b(), but both of these functions sits in global EC. So its like this:
```
+---------------------------------------+
|										|
|  		GLOBAL EXECUTION Context 		|
|		myvar = 1						|
|										|
|										|
|		+-----------------------+		|
|		|						|		|
|		| A's execution context |		|
|		| 						|		|
|		+-----------------------+		|
|										|
|										|
|		+-----------------------+		|
|		|						|		|	
|		| B's execution context |		|
|		| myvar=2				|		|
|		+-----------------------+		|
|										|
+---------------------------------------+
```
Hence, if a variable is not present in its execution context, then it keeps searching upwards until it reaches Global EC. 

Few examples of scope chain:
Ex 1.
```
function b(){
	var myvar = 2;
	function a(){
		console.log(myvar);
	}
	a();
}

var myvar = 1;
b();
```
Output:2

Ex 2.
```
var myvar = 1;

function a(){
	(function(){
		(function(){
			console.log(myvar);
		})();
	})();
}

a();
```
Output:1

Ex 3.
```
function a(){
	console.log(myvar);
}

function b(){
	var myvar = 2;
	a();
}

b();
var myvar = 1;
b();
```
Output: undefined //Hoisting 
		1
Ex 4.
```
if (false){
	var x = 'Se';
}
console.log(x); //undefined
```
Ex 5.
```
function a(){
	console.log(a);
}
a();
```
GEC is created that allocates the memory for function 'a'. Now line by line execution takes place, when a(); statement is reached. The EC for 'a' is created. Since no variables or functions are present in a() hence no memory allocation. Now the execution reaches a line 'console.log(a)', since the variable 'a' is not present in a(), so it looks into its parent EC which is GEC. Now GEC has allocated memory for a, which is the body of a function of 'a'. Hence the body of function 'a' is called. i.e. function a()

#Asynchronous Callbacks and EVENT QUEUE
We know that callbacks are fired on event completion, like when something is clicked or when some response has been fetched from API request. But Javascript is always synchronous. So how does this async execution happens?

We know that when the JS code runs, the execution context are created and stored in execution stack. And when these callbacks are encountered in the code, they are stored in a Event Queue. The funda is First Javascript executes all the execution context present in the stack. Only when the stack is empty, it will start looking into the event queue. And when event is triggered then these callbacks are fired.

Ex:
```
setTimeout(function(){
	console.log('Time out')
},0);

function delay(){
	var dd = new Date().getTime()+5000;
	while(new Date().getTime() < dd){

	}
	console.log('Delay Over');
}

function clickHandler(){
	console.log('clicked');
}

document.addEventListener('click',clickHandler);

delay();
console.log('Script code executed.');
```
Click the browser after refreshing, we will get no response but only when all the execution context is executed. So the output will be:
```
Delay Over
Script code executed
Timeout
clicked
```

**Explanation:**
First a Global execution context is created, stored in stack. And then EC for delay is created stored in stack. The callback function and timeout function is stored in event queue. The delay() starts getting executed. After that GEC is executed. Finally when Execution Stack is empty. The timeout is executed and then click callback is executed.


##TYPES AND OPERATORS
We don't define a variable type in Js but Js figures it out dynamically when the code is running.

A 'primitive data type'	is the type of data that represents single value. i.e its not an object. There are six primitive data-types in JS and they are:

1. undefined
2. null (type=object)
3. boolean
4. number
5. string
6. Symbol(used in ES6 next version of JS)

**Javascript Coercion(Typecasting)**
```
console.log(1+'2'); //12
```
This is coercion where the result is string.

**Comparision Operator**
	
Its necessary to note the operator precedence rule(how operators are manipulated) before digging deeper. The complete list of operators precedence is given in https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Operators/Operator_Precedence

Now if associativity='right to left' then it means that the operation starts from right towards left and if associativity is from 'left to right' then the operation starts from left towards right.

So these operators (comparison operators and logical operators) has associativity from left to right: <,<=,>,>=,==,instanceof, ===, !==, ||, && etc. (many more are there).

Lets try few examples to clarify.
```
console.log(1 < 2 < 3);
```
Output?

Exp: Since < has associativity from left to right, so first '1 < 2' is manipulated. Since 1 is less than 2, so the answer is true. But true is a boolean, so its interpreted into number which becomes 1. Now true < 3 means 1 < 3 which is also true. Hence the result of the above statement is true.

Likewise: console.log(3 > 2 > 1); is false. Same explanation. So if we look into the above operators and its associativity we see many interesting logical statements.
```
console.log(2 == 1 == 0); //true
console.log(2 != 1 == 0); //false

console.log(2 === 1 === 0); //false
console.log(2 !== 1 === 0); //false
```
Since comparison is now inlcuding 'type' so it simply gives false.

These operators(assignment operators) has associativity from 'right to left': =, +=, -=, etc.	 		
```
var x = 1, y = 2, z = 3;
x = y = z
console.log(x,y,z);
```
Here, since '=' has an associativity from right to left, so first y = z is calculated, so y = 3. Now x = y is computed where x = 3. Hence, the value of all variables are 3.

**Negative Effect of Typecasting and === the Life saver.**

So in the above examples we saw how typecasting of boolean variables was done dynamically into 0 and 1, and used in the expression. But this typecasting sometimes can be fatal.

Now lets see the ambiguities of javascript language in terms of comparison and typecasting.

Number('3'); 		3
Number(undefined);	NaN
Number(null); 		0
Number(false); 		0
Number(true);		1
Number("");			0
Number("false")		NaN

So we see the typecasting is not so logical. Now lets create more confusion.
```
"3" == 3; 		//true
false == 0; 	//true
null == 0;		//false
null < 1;		//true
"" == false;	//true
"" == 0			//true
```
**Why use === and not == ?**

So say, we declare a variable as follows:
```
var a = false;
```
//In between we have a large number of code, and then we have this statement:
```
if(a == 0){

}
```
//Then the above condition will be true.
So in such case, we use === to compare the VALUE as well as the TYPE.

We can visit this link(https://developer.mozilla.org/en-US/docs/Web/JavaScript/Equality_comparisons_and_sameness), that gives us the difference between == and === when it comes to comparision.

In almost 99% of the time we must use ===. We use == only in cases when we are sure that we just want to compare values and not type.

**Booleans**
	
Say we have a statement as follows:
```
if(a){
	//some code
}	
```
Now the if statement will NOT be executed if the values of 'a' is one of the following: false,null,undefined,"",0. 
```
Boolean(null);		false
Boolean(undefined);	false
Boolean("");		false
Boolean(0);			false
```
Apart from these four, if any other value is present, then the if statement gets executed, even its {} or [].

**OR operator - The Unsung Hero**
	
The || operator has some more significance than just simple logical comparision. For reference, lets call these values -> null,undefined,false,'',0 as 'empty' values.	

1. If we use any non-empty values(say x) with any of these empty values then we always get non-empty values.

Eg:
```
var x = 'hi';
x || null;
undefined || x;
'' || x;
false || x;
x || 0;
```
all expression gives us 'hi'.

2. If we use both the values as non-empty ones, then we always get the first value. Eg, 
```
1 || 2; 		= 1
2 || 1; 		= 2
1 || 2 || 3; 	= 1
```
3. If we have both the values as empty values, then we always get the last value. Eg.
```
null || undefined; 		= undefined
0 || null || false; 	= false (Remember the associativity law)
```
Ex.
```
function hello(name){
	name = name || 'Enter your name';
	console.log(name);
}
```
So if we call this function with or without name parameter, it will work fine. No need to use if statement.

And if we use '&&' operator as above, then we will always have empty value. And if we consider the above three conditions, '&&' operator works just the opposite.

##EXTRA STUFF

When we have code like this
```
<html>
	<head>
		<script src="lib1.js"></script>
		<script src="lib2.js"></script>
		<script src="lib3.js"></script>
	</head>
</html>		
```
This does not mean, that different execution stacks are created for each file. But at runtime, all the three files are stacked one upon another creating one file. (Normally in production, we should always keep one file).

So in lib1.js has a variable defined as
var libraryName = 'lib1';

And in lib2.js also has a variable defined as
var libraryName = 'lib2';

Then window.libraryName will have the value whose script is loaded at last. So we see many frameworks having code like this:

window.libraryName = window.libraryName || 'my_lib_name';

So if the libraryName is already defined, it does not assign it else it assigns the new name 'my_lib_name'.


##SUMMARY:
When you read code, create execution stack mentally without forgetting how execution context are created and stored in the stack. Remember the scope chain and event queue. And if required remember Hoisting principle. Hence four things to remember

1. Execution Stack
2. Event Queue
3. Scope Chain
4. Hoisting