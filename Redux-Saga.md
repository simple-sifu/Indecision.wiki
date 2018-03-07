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

Generators are functions which can be exited and later re-entered. Their context (variable bindings) will be saved across re-entrances.

generators are cooperative, which means that it chooses when it will allow an interruption so that it can cooperate with the rest of the program

# watchers & workers
The main saga file is usually split into two different classes of sagas

