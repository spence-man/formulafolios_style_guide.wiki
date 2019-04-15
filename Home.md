# FORMULA FOLIOS STYLE GUIDE

*A mostly reasonable approach to PHP/CSS/HTML/Javascript*

## Table of Contents

* [PHP](#php)
  * [Whitespace](#php--whitespace)
  * [Classes](#php--classes)
  * [Functions](#php--functions)
  * [Arrays](#php--arrays)
* [CSS](#css)
  * [Sass](#sass)
  * [naming](#naming)
  * [compiling](#compiling)
* [Javascript](#javascript)
  * [modules](#modules)
  * [naming](#naming)

PHP
===

> **Note**: this guide follows the PSR2 standard with some minor alterations to fit our code base.

<a name="php--whitespace"></a><a name="1.1"></a>
[](#whitespace) **Whitespace**

Parenthesis MUST have a single space between opening brace

```
// Good
function sampleFunction() {

}
// Bad
function sampleFunction(){

}
```

Functions or Control Structures with arguments must have open and closing single spaces, and a space after each argument

```
// Good
function sampleFunction( a, b ) {

}
// Bad
function sampleFunction(a,b){

}

// Good
if ( $this === true )

// Bad
if ($this===true)
```

<a name="php--classes"></a><a name=""></a>
[](#php--classes) **Classes**

Class names must be in  Pascal Case (Upper Camel Case)

```
// Good
class SomeClassName {

// Bad
class someClassName {
class some_class_name {
class SOME_CLASS_NAME {
```

<a name="php--functions"></a><a name=""></a>
[](#php--functions) **Functions**

Function names must be in Snake Case

```
// Good
function this_is_good() {

}
// Bad
function thisISNotGood() {
function NEITHERISTHIS() {
function andthisaswell() {
```

<a name="php--arrays"></a><a name=""></a>
[](#php--arrays) **Arrays**

PHP Arrays MUST use the bracket symobl instead of array()

```
// Good
$my_array = [];

// Bad
$my_bad_array = array();
```

### Javascript

### CSS

### HTML

