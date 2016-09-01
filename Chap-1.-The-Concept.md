Don't immitate, understand!

## Terminologies
**Syntax Parser:** A program that reads our Javascript code and determines what it does and if the grammer(syntax) of our code is correct or not.

**Lexical Environments:** of anything in a code means where it sits and what surrounds it physically.

Eg 1.
	function hello(){
		var a = 'Hellow World';
	}

Here we can see that a variable 'a' sits inside a function called 'hello'.

Eg 2.
	function a(){
		function b(){

		}
	}

Here function b() sits inside function a()

Eg 3.
	function a(){

	}

	function b(){
		a()
	}

Here a() is just being called inside b() and a() does not sit inside b() physically.

## Execution Context: While we can have many lexical environments in our program, but the one that is currently running is managed by the Execution Context. It can contain things more than what we have written in our program since our program is translated or processed by other programs.

****So Execution Context is a wrapper around the lexical environment that is currently running.****
