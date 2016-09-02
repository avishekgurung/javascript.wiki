##Memory Leaks
In Javascript, we rarely think of memory management. But as applications become more complex and Ajaxy. And visitors stays in the page for long time, the browser may occupy 1GB+ memory or more.

In Java/Javascript, if the object in a memory is no more referenced (meaning if there are no reference variable pointing to that object), then a Garbage Collector (of browser in case of JS), cleans these un-referenced object and frees up the memory.

Memory Leak happens if some how, these objects are not removed from the memory. Memory Leaks can happen because of Browser Bug, Browser Extension Bug or Bad Code Architecture.

Garbage Collection Example:
```
Create an html page
<head>
  <title>practice</title>
</head>

<body>
  <h1 align="middle">Understand Javascript: The weird parts</h1>
  <h2>Basics</h2>

  <div id="message">
    This is a message that is related to Garbage Collection.
    <div>Browser Bugs</div>
    <div>Browser Extension Bugs</div>
    <div>Bad Code Architecture</div>
  </div>

  <script type="text/javascript" src="practice.js"></script>
</body>
```
```
function getMessage(){
return document.getElementById("message")
}

var message = getMessage(); //line 1
document.body.innerHTML = ""; //line 2
```
Here the line two, cleans up the body of an html page and its children. But it cannot clean the message object, that is storing the whole 'message' id div from the memory. Even though, this div is not visible in the page, but it remains in the memory and we can use them leisurely.

Now if we add this code,
var message = '';
The 'message' div is now freed from the memory and it will no longer be available to anyone. Meaning, even if we write x = getMessage(), then x will contain null.

*So this is how Garbage Collector works, the moment an Object loses it reference, it is removed from the memory.

INTERNET EXPLORER < 8, experienced, this bad memory leak, where it was not able to clean the reference between DOM Objects and Javascript.
```
function setHandler(){
 var elem = document.getElementById("id");
 elem.onclick = function(){

 }
}
```
elem and its closure was never cleaned.

**What can cause memory leak?**

1. setInterval/setTimeout
If we do not clear the intervals, then the functions used are referenced internally and they are not cleaned until the interval is cleared.

2. Closures
```
function f(){
	var a = "some really long string 1";
	var b = "some really long string 2";
	.
	.
	.

	return function(){
		//something
	}
}
```
We know that in closure, the external function's variables always live in the memory until and unless the internal function is present in the memory. And Javascript does not keep only those variables that are used by the internal function in the memory, but keeps everything.

So until and unless we have reference to the internal function, the data of external and internal function is alive in memory.

##Event delegation

Its a technique to handle the events of all the child in a parent element. Say we have a table, where we need to add event handler to all its cells. If this table has 1000 cells then adding event handler to all its cell can be a serious performance issue. So we add a single event handler to the table, intercept it and use them.

The event delegation is possible because of two things:
1. **event bubbling**
2. **target element**

If any event occurs in a child, then this event bubbles up to all its ancestors. And to check on which child was this event fired, we have 'target' element to identify.

**Advantage:**
Since there are less event handlers, hence the performance will be better.
And if we are adding children to an element, no need to manually add event handlers to them since we are handling it in the parent.

NOTE: blur,focus, load, unload events do not bubble. If we are trying to use event delegation to handle mousemove and mouseout then there is a serious risk of creating performance issue.

And if we want the event bubbling to stop at particular point, we use event.stopPropagation().

NOTE: event.preventDefault() is used to prevent element from doing its normal work. Eg not submitting a form when we press submit button.

Example: Passing the event to the top parent only if the cell number is odd.
```
<div id="one">
	<table id="two">
		<tr>
			<td>1</td><td>2</td><td>3</td>
		</tr>
		<tr>
			<td>4</td><td>5</td><td>6</td>
		</tr>
		<tr>
			<td>7</td><td>8</td><td>9</td>
		</tr>
		<tr>
			<td>10</td><td>11</td><td>12</td>
		</tr>
		<tr>
			<td>13</td><td>14</td><td>15</td>
		</tr>
	</table>
</div>
```
```
var one = document.getElementById("one");
one.onclick = function(event){
	console.log("One clicked");
}

var two = document.getElementById("two");
two.onclick = function(event){
	var cellNumber = Number(event.target.innerText);
	console.log(cellNumber);
	console.log("Two clicked");
	if(cellNumber%2 == 0){
		event.stopPropagation();
	}
}
```

##NOTE
**Why do we use typeof(x) !== 'undefined' to check if x is defined/undefined.**

We do not use x !== undefined to check if x is undefined or not because if x is not declared then it will throw an error. But typeof does not throw an error.

##MODULE Design Pattern
	There are many design patterns in Javascript. This is Module Design pattern.

Module Design Pattern is one of the superb technique of coding in Javascript to give more security to the code and also to prevent any name clashes. In most of the npm packages, we see this technique being used. 
```
Module = (function(){
	var map = {
		1:'One',
		2:'Two',
		3:'Three'
	}

	var getWord = function(number){
		var result;
		if(map[number]){
			result = map[number]
		}
		else{
			result = 'Out of range';
		}
		return result;
	}

	return {
		getWord:getWord
	}
})();
```
See this example of Module Pattern. Here, the only thing that is available to the users will be Module Object and its one function called getWord. We can write numerous private methods/variables in the Module which cannot be accessed outside Module.

Likewise, we are free to use any variable/method names inside the module, as its not global and is safe from any clashes (the name we use may have already been used in the global scope)

Design Pattern prevent variables/function name clashes and providing more security.

https://toddmotto.com/mastering-the-module-pattern/

I can append more Module properties later by using:
```
Module = (function(Module){
	var getName = function(){
		return "Avishek";
	}
	Module.getName = getName;
	return Module;
})(Module);
```
Now our Module will have added property: getName

Features:

1. Allows us to add private methods/variables to object.
2. Allows us to add public methods/variables to object.
3. Allows us to do encapsulation.
4. Prevents clashing of names with other scripts.

##Native Object Vs Host Object
Native objects are the objects that is available anywhere whenever there is Javascript, like Date(), Math, parseInt() etc

But Host objects are the ones that are provided by the environment. Eg, document, window is provided when we use JS in browser. When we use node js, a 'module' object is made available.

##NOTE
**Difference between: function Person(){}, var person = Person(), and var person = new Person()**
```
function Person(){} 
```
is a function declaration

```
var person = Person();
``` 
is invoking a function and assigning the return value of function to a variable person.

```
var person = new Person();
``` 
is creating an object by using function as function constructor. i.e. we are using function to create an object.


##When do we use document.write?
Its basically used by the third party vendors to include their script in our code. like Ads or Google Analytics.

##NOTE
**Have you ever used JavaScript templating? If so, what libraries have you used?**

Yes. Meteor Blaze template engine.

##Same Origin Policy and CORS(Cross Origin Resource Sharing)
	Browsers follow same origin policy, meaning a resource can be shared between two pages(entities) if they have the same origin.	
Two pages(entites) have the same origin if the protocol, hosts and the port are the same. If any of these differ then one page cannot share the resource with another. This was the traditional way of resource sharing. 

But CORS allows us to share resources from different origin.

We need to create a CORS object in the client, and the server which allows access to the resource should be configured too.
```
var xmlhttp;
xmlhttp = new XMLHttpRequest();
xmlhttp.onreadystatechange = function(){
    if (xmlhttp.readyState == 4 && xmlhttp.status == 200){
        callback(xmlhttp.responseText);
    }
}
xmlhttp.open("GET", "https://jsonplaceholder.typicode.com/posts", true);
xmlhttp.send();


function callback(result) {
    console.log(result);
}
```

##Mutable Vs Immutable
```
 Mutable: Can be changed
 Immutable: Cannot be changed.

 var x = 1;
 var y = x;
 y = 2;
 //x value is still 1 so its immutable

 var x = {name:'Avishek'};
 var y = x;
 y.name = 'No name';

 x.name is 'No name'. Hence x here is mutable.
```

##NOTE
**Explain the differences on the usage of foo between function foo() {} and var foo = function() {}**

The first declaration works fine javascript with hoisting whereas the second statement gives an error foo is not a function in hoisting.

##How to make web page load faster?
	
1. Compressing
	We can compress the JS code, so that the loading of the script takes less time. But before that we need to make sure that the syntax of our code is correct else compressing might give some error. We can check our JS code with JS Lint and then do compressing by using YUI compressor.

2. Placing code at End
	Placing the JS code at the end, loads the DOM elements (like images) giving a user an illusion that the page is rendered fast. And after this, we can go ahead loading our JS code.

3. Caching the files
	We can cache the JS files so that the request is not made to the server for JS file everytime.

4. Using one JS script
	Keeping separate JS files can increase the load time. If we combine them into one, only one file is loaded.

5. Gzip
	We can configure the server in such a way to see if the browser can handle the zipped files or not. This method drastically reduces the size of a file(by around 

6. Reducing image sizes.

7. CDN hosting

8. Using SPA, as the whole HTML and many JS files are not called again and again.


##WEB PROTOCOLS
**URL** http://meyerweb.com:3000/directory/file.html

So what does URL represent? It contains an address of a computer that is denoted by meyerweb.com (This domain name is mapped to some IP address). And it also tells us which port is opened for it and which file and also the protocol that is used to communicate.

**Web Protocols**

The messages that are sent across the network(i.e from one computer to another) are divided into packets. These packets are independent of one another, meaning it can take different route to reach the destination. Its the duty of the IP to send them from source computer and make them reach the destination. The destination collects the packets which might not be in proper order. So its the TCP that maintains the order and displays proper messsage to the destination.

The IP is stateless/connection less, meaning it does not continue to open connection between the source and the destination.

The interraction between the web server and the web browser uses TCP/IP protocols. Common TCP/IP protocols are:

**HTTP**

This is a standard protocol for communication between the web server and web browsers. 

**HTTPS**

It stands for Hyper Text Transfer Protocol over Secure Socket Layer. Its actually a secure form of HTTP.

Normally, the data sent between browsers and servers are plain text. Anyone intercepting the communication can steal the information. Secure Socket Layer, encrypts the data and the link that is being used and makes the transmission safe.

Any website that uses HTTPS needs to have SSL certificate installed on the server. These certificates are normally provided by the trusted third party referred to as Certificate Authority.

Hit the lock icon, when any site uses HTTPS, it gives some information of the organization.

**FTP**

While HTTP is used to display file to the browser from server, FTP is simply used to transer file from one computer to another.

**HTTP Requests:**

**GET**

It requests data from a specified source. Reads a resource.

**POST**
Submits data to the specified source. Create a resource.

These are the two most common HTTP request. Lets learn their differences:

1. GET requests can be cached. POST request cannot be cached.
2. GET requests remain in browser history. POST request cannot remain in browser history.
3. We have discussed that GET is used to fetch data. But what kind of data is need, or how much of data is needed, for this we need to give some information to the server. So we need to send some information to the server. 

In POST, we are submitting data to the server, so here too we send data to the server.

So in both cases, we are send data to the server. BUT in GET the information can be sent only through URL or cookies. But in case of POST, the data we are sending to the server is in the BODY. So POST url can be pretty clean and hold many information in body. Hence, POST can contain large data whereas GET has restrictions on the data length.

4. And since GET sends its data through URL so its data is pretty visible and hence insecure whereas its not the case in POST.

There are other requests and they are:

**HEAD**

Its same as GET just that it requests for only HTTP headers and not body document.

**PUT**

Puts the file/resource at a specified URI. If file is already there it replaces it. Updates a resource.

**DELETE**

Deletes the file/resource at a specified URI. Deletes a resource.

**OPTIONS**

Its used by the client to find the HTTP method and other options supported by the server

**CONNECT**

Its used by the client to establish a network connection. Eg in xmlHttpRequest.


##BROWSER SERVER CYCLE
	
The complete flow on what happens when we type url in the browser

1. The user enters "www.google.com"

2. The browser searches its cache to find the IP address of the given domain name. Browser normally caches them from 2-30 mins.

3. If it does not find, the browser makes a call to OS to see if the IP address is present in the OS cache. 

4. If the IP is not present in the OS cache, then the request is made to the router cache.

5. If IP is not present in the router cache, then the request is made to the DOMAIN NAME SERVER. The DNS server can be located physically at different places. The request is made to the ISP's DNS server. Some recursive search is done, like it searches where .com's are present, and then it looks where google.com is present. Finally we get an IP of www.google.com

6. Once the IP is known, the browser send an HTTP request to the google server.

7. The google server sends the reponse with permanent redirect(301). It tells the browser to go to https://www.google.co.in.

8. The browsers follows the response and sends the request again to https://www.google.co.in

9. The server now sends a response file back to the browser.

10. The browser reads the file's header meta tag. Depending on it, the browser will parse the HTML and display it if the response page is HTML. If its PDF, it will download.  
```
<head>
	<meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
</head>
```
11. The brower starts rendering the HTML page. And it sends further request for various other embedded files like JS, CSS, Images etc since these files are placed in different CDN networks.

In step 7, we could see that the server did not give the reponse immediately but asked the browser to redirect. One reason to do this is because of search engine rankings. If there are two urls for same page then search engine may consider them to be different sites. But search engine identifies permanent redirect, so any request going to www.google.com or www.google.co.in will be considered the same, hence higher ranking as more request flows to these two urls.


