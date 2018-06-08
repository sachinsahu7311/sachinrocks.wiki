Advantage
* Each javascript function support some browser.but when we use typescript its convert into ecma script 5 javascript.
* Ability to defining types like 
``let msg="hello world"``
so its take always string type if you assign in number its throw error but if you want to assign a number so you can declare like that
`let msg:string|number="hello world"`

# Let Const
let is used for block level scopping
const if you want to declare as immutability
`const message="hello"`
message='' //its throwing error as 
* In a const only object reference is immutability
example
`
const message={
hello:"hello sourabh"
}
message=null; \\that is error

message.hello="sachin" //valid
`

# Arrow Function =>
* function create our own scope in function
* when we use arrow function that are not created new scope its taking which the function itself is define
* typescript internally doing same create var that and assign 
* if we want to use existing scope so arraow function help us. 