Variables

Types of Variables
1.var
2.let
3.const

>var
•var is a global and functional scope.
•we can do declaration,initialization and assignment.
•can redeclare and reassign.

Example:
    var a=5;
    var a="hello"
    console.log(a); // hello

    console.log(a);
    var a=10; // undefined

>let
•let is block and functional scope.
•we can do declaration,initialization and assignment.
•can't redeclare and reassign.

Example:
    let a;
    a=5;
    console.log(a); // 5

    console.log(a);
    let a=10; // Error

>const
•let is block and functional scope.
•we can only initialize it.
•can't redeclare and reassign.

Example:
    const a=5;
    console.log(a); // 5

    console.log(a);
    const a=10; // Error

    