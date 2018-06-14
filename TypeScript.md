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

# import export
* export function variable class constant.
* and use in import file 
* when we run this we got error require is not deinfe.because javascript convert it to require .
* type script use common js function to define the module.
* The browser does not support common js out of box.
* we can use system js its loading module in common js format.
* so we have to load js using system.import("js file path")//base path
* system.config{

}



