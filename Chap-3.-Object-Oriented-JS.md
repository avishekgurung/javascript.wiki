
##Inheritence
In many programming languages (C++,Java,etc), the inheritence has a complex concept with many keywords like friend,private,public, etc. So this is called Classical Inheritence.

But in JS, an inheritence is simply an ability of one object to access the methods and properties of another object. Thats all! And this is called Prototypal Inheritence.

## _ _proto_ _
The concept of inheritence in Javascript is very much similar to that of Java. 

Lets understand the concept first. We have an object B whose parent is an object A. Now if we want to access any property/method of B, then the program first looks into B's property/method and if it does not find, it looks into A's property/method. Now if A has a parent and if the property/method is not found in A then it looks into A's parent and this search chain continues.

We know that in Java the parent of all class is an Object class. Likewise in Javascript, the parent of all objects is the Object{}.

**Every object in Javascript has an attribute called __proto__. This attribute simply points to the object's parent. Thats all.**

**NOTE:** We never explicity, make an object's __proto__ point to another object because it will reduce the performance dramatically. We are doing it just to understand the concept of inheritence.
```
var person = {
	firstName:'Avishek',
	lastName:'Gurung',
	getFullName:function(){
		console.log(this.firstName + ' ' + this.lastName);
	}
}

var p = {
	firstName:'Tyler',
	lastName:'Durdon'
}

var q = {
	firstName:'Sam'
}

p.__proto__ = person;
q.__proto__ = person;

p.getFullName(); //Tyler Durdon
q.getFullName(); //Sam Gurung
```
We create two objects 'p' and 'q' and make its parent 'person'. Now p does not have 'getFullName()' method. So when we try to call this method in p, it looks into its attributes and methods. It does not find it so it looks into its parent person where it finds it. Like wise for q. Actually q does not have 'lastname' attribute which it borrows from its parent.

	
##Everything is an Object or Primitive Data Types
In Javascript everything is an object or primitive data types. Lets prove this with an example in modern browser.
```
var obj = {
    name:'Avishek'
};
var arr = [];
var fun = function(){};	
```
1. **obj.__proto__**
 
gives us Object{} (with some properties). Now this Object{} is the base object or the super object of all objects. Just as we have Object class in Java which is the super class of all class.

2. **arr.__proto__**
	
gives me [], which is actually a base object of all arrays that we create. Now give 'arr.__proto__.', it displays a list of array properties like push,pop, etc, that we normally use in an array. So when we give arr.pop(), it looks for pop() in the current array, does not find it and then looks into its base class [] and finds it.

Now if we do arr.__proto__.__proto__ we get Object{}, meaning the base class of all array also points to our super class Object{}

3. **fun.__proto__** 

give us an empty function{}. Likewise if we give 'fun.__.proto__.' , then we see list of properties like bind,call and apply, etc which every function has access to. Same concept of arr.	

So the hierarchy is like the one of Java

Our obj (manually created) -------------------------------->|
							    |	
Our arr __proto__ ------> [] (Super arr) __proto__  ------->|---- Object{}					
    							    |
Our fun __proto__ ------> {} (Super func) __proto__ ------->|	


Fetching only its own property:
```
var person = {
    firstname:'default',
    lastname:'default',
    getFullName:function(){
        return this.firstname+' '+this.lastname;
    }
}

var avishek = {
    firstname:'Avishek'
}

avishek.__proto__ = person;

for(var key in avishek){
    console.log(key);
}

//prints the properties of avishek as well as person

for(var key in avishek){
    if(avishek.hasOwnProperty(key)){
        console.log(key);
    }
}

//prints the properties of only avishek
```
**NOTE:** Object.keys(avishek); //gives ['firstname'] only


	
##FUNCTION CONSTRUCTORS AND NEW OPERATOR ** (important for frameworks)
There is another way to construct a JS object, which is by using a 'new' operator and a function which we will use it like a constructor. 
```
function person(firstname,lastname){
	console.log(this);
    this.firstname = firstname;
    this.lastname = lastname;
}

var p1 = new person('Avishek','Gurung');
console.log(p1);

var p2 = new person('Saurav','Kumar');
console.log(p2);
```
Exp: The function 'person' is just a simple function we have learned so far. We know that in every function, the 'this' variable points to some object and in above function it should point to 'window' object.

Now, we have statement: var p1 = new person('Avishek','Gurung'). The significance is the 'new' operator. When we use new operator before function, it sets the 'this' variable of function to point to an empty object {}. Now the properties of this {} are created and set (firstname,lastname) and finally this object is returned automatically. Remember that the function is being invoked in this line as usual. Such things can be checked by consoling.

Until and Unless, this function does not return any other object, the var p1 will now hold, the freshly created object. If this function return any object like {message:'I got in the way :)'}, the var p1 will hold the returned object.


##PROTOTYPE property:

We know, every object has an attribute called __proto__ which points to its parent object. When we access any attribute in an object and if its not present then it looks into object's __proto__.

Now EVERY function has an attribute called 'prototype' which is an OBJECT (probably an empty object). This prototype object finds its significance when we use function as a constructor. And when we are using function as a constructor we can populate this protoype object, such that any objects that are created from this function (using it as a constructor) will now have its __proto__ pointing to this prototype object. Thats it!

So anything in the prototype will be available to all the objects and only one copy of them is present.

Eg:
```
var Person = function(firstname,lastname) {
	this.firstname = firstname;
	this.lastname = lastname;
}

Person.prototype.getFullName = function(){
	console.log(this.firstname + ' ' + this.lastname);
}

var p1 = new Person('Avishek','Gurung');
console.log(p1);
p1.getFullName();
console.log(Person.prototype === p1.__proto__);
```
We see that an object p1 is created from Person function constructor. So p1 has two attributes firstname and lastname. Now we also added getFullName method to Person's prototype object. So when we try to fetch getFullName() of p1, it does not find in its own attribute list so it now looks into __proto__ object, which is now 'prototype' of Person.

So this also a concept of inheritence.


**Important:**

Lets say we create our constructor as follows:
```
var Person = function(firstname,lastname) {
	this.firstname = firstname;
	this.lastname = lastname;
	this.getFullName = function(){
		console.log(this.firstname + ' ' + this.lastname);
	}
}
```
The objects created from this constructor will also work same as above. Say we create 100 objects then all the objects will now have a method 'getFullName'. But if we add this method in the prototype object, then all the objects created will have their __proto__ point to protoype object of Person, hence a single copy of method 'getFullName' will be used by all objects thus reducing our memory space.


The methods/attributes will work like static methods/variables in Java.

**Important: **
Lets use the same function as above.
```
Person.prototype.age = 123;

var p1 = new Person('Avishek','Gurung');
p1.__proto__.age = 2;

var p2 = new Person('Sam','Witwicky');
console.log(p1.age); //2
console.log(p2.age); //2
```
Since only one attribute 'age' is available to all the objects so changing by one object will have this changed value in all the objects.


##BUILT-IN function constructors:
We have the same concept when we declare variables like this:
```
var n = new Number(2);
var s = new String('hi');
```
Lets understand the first example. Here Number() is a function, which is invoked using 'new' operator. Just console n, we will see its an object. Now n has various methods like n.toString(),n.toFixed(), etc. But these methods are not n's method. They are actually a prototype property of Number. If we type 'Number.protoype.', we get all these methods.

Now this concept of prototype is very important to understand as its used in many frameworks. Say we want to create a method that is available to all the strings, we attach to String object's prototype.

Eg 1. Lets create a method that gives me the reverse of a string  and another method that concatenates two string with space in between.
```
String.prototype.reverse = function(){
    var str = this.toString();
    return str.split('').reverse().join('');
}

String.prototype.concatWithSpace = function(s2){
    var s1 = this.toString();
    return s1+ ' '+s2;
}

var str = 'Avishek';
console.log(str.reverse()); //kehsivA
console.log(str.concatWithSpace('Gurung')); //Avishek Gurung
```
Eg 2.
```
Number.prototype.isPositive = function(){
    return this > 0;
}

var n = 3;
console.log(n.isPositive())
```

3.isPositive();// we cannot write this, it gives an error.

Likewise, we can create these generic method for all Objects.

**DANGEROUS ASIDE:**
In general, we should not use Function Constructor for primitive data types, the reason being the follows:
```
var n = 3;
var m = new Number(3);
console.log(n == m); //gives true
console.log(n === m); //gives false
```
**DANGEROUS ASIDE**
This is the one which I faced in meteor.js, took lot of time to fix.

Arrays are objects in javascript. And when we create array in JS as arr = [11,12,13], its actually creating an object with key:value pair, like:
```
{
	0:11,
	1:12,
	2:13
}
```
So the following program works as expected:
```
var arr = [11,12,13];

for (var index in arr){
	console.log(index+ ' '+ arr[index]);
}
```
But what if some framework adds some properties to the array, like
```
Array.prototype.test = function(){
	return 'test';
}
```
then we are adding another attribute to the array. So the above for loop will give me numbers as well as body of a function.

So its recommended not to use 'for each' in array. We should use the traditional for loop.


##ANOTHER WAY TO CREATE OBJECT: PURE PROTOTYPAL INHERITENCE
```
var person = {
    firstname:'Default',
    lastname:'Default',
    greet:function(){
        return 'Hi '+this.firstname;
    }
}

var john = Object.create(person); //Moreover it Clones an object.
john.firstname = 'John';
console.log(john.greet())	
```
//Most of the new browsers follow this.

When the old browsers does not support the code that is supported in new browser, then we use the concept called 'polyphill'. Some brief info about this is provided in video 63. 

##ONE MORE WAY TO CREATE OBJECT
```
var person = new Object({name:'avishek'});
```

##CLASSES in ES6
Now ES6 is putting many new features in JS like the concept of classes, extend etc. Its actually the same but just another way to code. Its just done to attract programmers of other Object Oriented language.

##PROTOTYPAL INHERITENCE IMPLEMENTATION
	
Lets note few things before we implement this. We implement inheritence of only method and not attributes, since its prototypal so method is of higher significance.

If we need classical inheritence, we do with __proto__.

1. We should fetch all the parent's method in a child.
2. We should be able to overide the parent's method in a child.
3. We should not disturb the parent's method.
```
var Mobile = function(name) {
	this.name = name;
}

Mobile.prototype.description = function(){
	console.log('Old Style Mobiles');
}

Mobile.prototype.getName = function() {
	console.log(this.name);
}

Mobile.prototype.camera = function() {
	console.log('Has back camera');
}

//********************** thats all for parent ********************

var SmartPhone = function(name) {
	this.name = name;
}

//************* inheritence being done *************
SmartPhone.prototype = Object.create(Mobile.prototype); //does the deep cloning

//************* Overriding parent's method **************
SmartPhone.prototype.description = function() {
	console.log('New Style Mobiles');
}

//************** Overiding but still keeping parent's method **********
SmartPhone.prototype.camera = function() {
	Mobile.prototype.camera();
	console.log('Has front camera');
}

var oldPhone = new Mobile('Nokia 6600');
oldPhone.getName();
oldPhone.description();
oldPhone.camera();
console.log('--------------------------------');

var newPhone = new SmartPhone("Xiaomi Mi4");
newPhone.getName();

newPhone.description();
newPhone.camera();
console.log('--------------------------------');

//************ Keeping the Parent intact ***********
var oldPhone1 = new Mobile('Nokia 6600');
oldPhone1.getName();
oldPhone1.description();
oldPhone1.camera();
console.log('--------------------------------');
```

