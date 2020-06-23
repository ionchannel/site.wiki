# Day 7

## JavaScript Review

***


1. Javascript only works within a browser using the `<script> </script>` tag.
2. Javascript is the programming language of the web.
### List of data types
- String
```
name = "Sebastian" // a string variable
age = "13" // also a string
```
- Integer
```
myage = 13; // this is an integer, a whole number (can also be negative)
pi = 3.14159265358979 ... // a float; a fractional number
```
- Boolean
```
IsOld = false; // boolean data type
cars = [`bmw, ford, gmc']; // collection data type is called an array
alert(cars[0]); // this will return "bmw"
```

- Conditionals
```
x = 5
if(x > 0){
     console.log("greater");
} else if (x < 0) {
     console.log("less");
} else {
     console.log("0");
}
```
5. Math in Javascript follows order of operations - BEDMAS - **B**rackets **E**xponents **D**ivision & **M**ultiplication, **A**ddition & **S**ubtraction

Common Math and Comparison Operators
- greater than = >
- less than = <
## = vs ==
= assigns a value to a variable
== checks for equality
!= checks for inequality

***


The four operations: +, -, *, and /.

## Search Bar

Use this code to make the search bar: 
```
            <button class="inputbox" onclick="myfunction()">Submit</button>
            <input class="inputbox" id="myinput">
```
Use this javascript to make it interactive:
```
        <script>
            function myfunction() {
                myinput = document.getElementById("myinput");
                alert(myinput.value);
                myinput.value = "";   
            }
        </script> 
```