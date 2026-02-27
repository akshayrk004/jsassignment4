## 1. Check if a number is positive or negative

Concept: if
Problem:
Write a program to check if a number is positive.
Example:
Input: 5 → Output: "Positive"

```
let num = 5;

if (num > 0) {
  console.log("Positive");
}
```

## 2. Check if a number is even or odd

Concept: if-else

```
let num = 4;

if (num % 2 === 0) {
  console.log("Even");
} else {
  console.log("Odd");
}
```

## 3. Check if a person is eligible to vote

Concept: if-else
Age ≥ 18 → “Eligible” otherwise “Not eligible”.

```
let age = 20;

if (age >= 18) {
  console.log("Eligible");
} else {
  console.log("Not Eligible");
}
```

## 4. Find the largest of two numbers

Concept: if-else

```
let a = 10, b = 20;

if (a > b) {
  console.log("A is largest");
} else {
  console.log("B is largest");
}
```

## 5. Find the largest of three numbers

Concept: if-else if-else

```
let a = 10, b = 25, c = 15;

if (a > b && a > c) {
  console.log("A is largest");
} else if (b > a && b > c) {
  console.log("B is largest");
} else {
  console.log("C is largest");
}
```

## 6. Check if a character is a vowel or consonant

Concept: if-else if-else

```
let character="a"
let ch = character.toLowerCase();

if (ch === "a" || ch === "e" || ch === "i" || ch === "o" || ch === "u") {
    console.log(character + " is a Vowel");
} else {
    console.log(character + " is a Consonant");
}
```

## 7. Grade the student based on marks

Concept: if-else if-else
Example:
90–100 → A
80–89 → B
70–79 → C
else → Fail

```
let marks = 85;

if (marks >= 90 && marks <= 100) {
  console.log("A");
} else if (marks >= 80) {
  console.log("B");
} else if (marks >= 70) {
  console.log("C");
} else {
  console.log("Fail");
}
```

## 8. Check if a number is divisible by both 3 and 5

Concept: logical AND (&&)

```
let num = 15;

if (num % 3 === 0 && num % 5 === 0) {
  console.log("Divisible by both 3 and 5");
}
```

## 9. Check if a number is in a range (10 to 50)

Concept: logical AND (&&)

```
let num = 30;

if (num >= 10 && num <= 50) {
  console.log("In range");
}
```

## 10. Check if a year is a leap year

Concept: combined conditions (&&, ||)

```
let year = 2024;

if ((year % 4 === 0 && year % 100 !== 0) || year % 400 === 0) {
  console.log("Leap Year");
} else {
  console.log("Not Leap Year");
}
```

## 11. Display day name based on day number

Concept: switch
1 → Monday
2 → Tuesday …
7 → Sunday

```
let day = 1;

switch (day) {
  case 1: console.log("Monday"); break;
  case 2: console.log("Tuesday"); break;
  case 3: console.log("Wednesday"); break;
  case 4: console.log("Thursday"); break;
  case 5: console.log("Friday"); break;
  case 6: console.log("Saturday"); break;
  case 7: console.log("Sunday"); break;
  default: console.log("Invalid Day");
}
```

## 12. Basic Calculator (Add, Subtract, Multiply, Divide)

Concept: switch
Inputs: number1, number2, operator (+, -, \*, /)

```
let num1 = 10, num2 = 5;
let operator = "+";

switch (operator) {
  case "+": console.log(num1 + num2); break;
  case "-": console.log(num1 - num2); break;
  case "*": console.log(num1 * num2); break;
  case "/": console.log(num1 / num2); break;
  default: console.log("Invalid Operator");
}
```

## 13. Check if a number is zero, positive, or negative

Concept: if-else if-else

```
let num = 0;

if (num > 0) {
  console.log("Positive");
} else if (num < 0) {
  console.log("Negative");
} else {
  console.log("Zero");
}
```

## 14. Check if a student passed or failed

Marks ≥ 40 → Pass
Else → Fail

```
let marks = 35;

if (marks >= 40) {
  console.log("Pass");
} else {
  console.log("Fail");
}

```

## 15. Check if a person is eligible for voting

Concept: if-else
Age ≥ 18 → “Eligible” otherwise “Not eligible”.

```
let age = prompt("Enter your Age");

if (age >= 18) {
 alert("Congrats you can vote!");
} else {
  alert("Wait for a couple of years");
}
```

## 16. Check if the person has a fever (normal temperature: 98.6F)

```
let temp = 100;

if (temp > 98.6) {
  console.log("Fever");
} else {
  console.log("Not Fever");
}

```

## 17. Check if someone has normal temperature: Normal temp= (98 to 98.9)

98.1 => normal
99 => not normal
97.9 => not normal

```
let temp = 98.9;

if (temp >= 98 && temp <= 98.9) {
  console.log("Normal");
} else {
  console.log("Not Normal");
}

```

## 18. You need to have 75% attendance to write the exam. Take the total number of classes and the number of attendances from the student and tell him if he can write the exam

```
let totalClasses = 100;
let attended = 80;

let percentage = (attended / totalClasses) * 100;

if (percentage >= 75) {
  console.log("Eligible for exam");
} else {
  console.log("Not Eligible");
}

```

## 19. If(5>4){ Console.log(“First if”) } If(10 >= 6){ Console.log(“Second if”) }

What will the output of the above code be?

```
Both conditions are true.

```

## 20. If(true){ Console.log(“1”) } If(false) { Console.log(“2”) } If(true){ Console.log(“3”) }

What will the output of the above code be?

```
1
3

```

## 21. What will be the output of the below code?

```
a score half
b scored half
102

```

## 22. Write a chained if / else-if statement to fill in the following conditions

val < 5 => Tiny
val < 10 => Small
val < 15 => Medium
val < 20 => Large
val >= 20 => Huge

```
let val = 12;   // You can change this value

if (val < 5) {
  console.log("Tiny");
}
else if (val < 10) {
  console.log("Small");
}
else if (val < 15) {
  console.log("Medium");
}
else if (val < 20) {
  console.log("Large");
}
else {
  console.log("Huge");
}

```

## 23. Use the switch case and create an application with the following roles.

admin => gets full access
subAdmin => gets access to create and delete courses
testPrep => gets access to create and delete tests
user => gets access to consume contents

```
let role = "subAdmin"; 

switch (role) {

  case "admin":
    console.log("You get full access.");
    break;

  case "subAdmin":
    console.log("You get access to create and delete courses.");
    break;

  case "testPrep":
    console.log("You get access to create and delete tests.");
    break;

  case "user":
    console.log("You get access to consume contents.");
    break;

  default:
    console.log("Invalid role.");
}

```

## 24. Guess the output

let a = 5, b = 10;
if (a > b && b > 0) {
console.log("X");
} else {
console.log("Y");
}

```
Y

```

## 25. Guess the output

let day = 3;
switch(day) {
case 1: console.log("Mon"); break;
case 2: console.log("Tue"); break;
case 3: console.log("Wed"); break;
default: console.log("Invalid");
}

```
Wednesday

```
