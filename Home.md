# FORMULA FOLIOS STYLE GUIDE

*A mostly reasonable approach to PHP/CSS/HTML/Javascript*

## Table of Contents

### PHP

1. [Whitespace](#whitespace)
1. [Classes](#classes)
1. [Functions](#functions)

### CSS

1. [Whitespace](#whitespace)
1. [Classes](#classes)
1. [Functions](#functions)

### JAVASCRIPT

1. [Whitespace](#whitespace)
1. [Classes](#classes)
1. [Functions](#functions)

### HTML

1. [Whitespace](#whitespace)
1. [Classes](#classes)
1. [Functions](#functions)

## PHP

> **Note**: this guide follows the PSR2 standard with some minor alterations to fit our code base.

### Whitespace
- [1.1](#whitespace)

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

### Classes
Class names must be in  Pascal Case (Upper Camel Case)

```
// Good
class SomeClassName {

// Bad
class someClassName {
class some_class_name {
class SOME_CLASS_NAME {
```
### Functions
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


### Javascript

### CSS

### HTML

