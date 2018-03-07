redux-saga is a library that aims to make handling side effects

Generators are used for async and was introduced in ES6.

# Syntax
Generators are defined using the special * keyword after the word function

 
    function* foo(){
        let x = yield 'please give me a value for x'
        let y = yield 'please give me a value for y'
        let z = yield 'please give me a value for z'
        return (x + y + z)

    }


# function* generator()

* Generators are functions which can be exited and later re-entered. Their context (variable bindings) will be saved across re-entrances.

* generators are cooperative, which means that it chooses when it will allow an interruption so that it can cooperate with the rest of the program

# yield/yield*
* the yield expression are used to pause the function and give out a value.

* Yield can also take in a value when we restart the function.

* yield* is used to delegate to another outside generator function.

# How to run the function *

1. We first invoke the function and store in a variable

1. The invocation of the function returns an iterable object back to us.

1. We can call next on this object to take us to the first yield point in the function

1. This call will give us back an object with the properties of value and done

1. We can continue iterating through this until we are done or stop at any point 

# Example

    function* foo(){

        let x = yield 'please give me a value for x'
        console.log(x) // 8

        let y = yield 'please give me a value for y'
        console.log(y) // 17

        let z = yield 'please give me a value for z'
        console.log(z) // 25

        return (x + y + z)

    }

    let generatorFoo = foo()
    // returns an iterable object stored in generatorFoo

    generatorFoo.next()
    //{ value: "please give me a value for x", done: false }

    generatorFoo.next(8) // stores the result you pass in into x
    //{ value: "please give me a value for y", done: false }

    generatorFoo.next(17) // stores the result you pass in into y
    //{ value: "please give me a value for z", done: false }

    generatorFoo.next(25) // stores the result you pass in into z
    //{ value: 50, done: true }

# Better Use Case
Asynchronous functions which call next when async function is done.

     function request(url) {
         makeAjaxCall(url, function(response){
             it.next(response);
         } );

     function* main() {
         var result1 = yield request("http://some.url.1");
         var data = JSON.parse(result1);

         var result2 = yield request("http://some.url.2?id="+ data.id);
         var data = JSON.parse(result2);

         console.log("The value you asked for: " + resp.value );
     }

     var it = main()
     it.next() // get it all started


# watchers & workers
The main saga file is usually split into two different classes of sagas

