# Redux Saga
* redux-saga is a library that aims to make handling side effects (i.e. asynchronous things like data fetching) in React/Redux applications easier & better

* A saga is a separate thread in your application that's solely responsible for side effects.

* Generators are used to make your async code look more synchronous making it easier to read, write, & test.

# BoilerPlate setup
    import { createStore, applyMiddleware } from 'redux'
    import { createSagaMiddleware } from 'redux-saga'
    import reducer from './reducers'
    import rootSaga from './sagas'

    // Create the Saga Middleware
    const sagaMiddleware = createSagaMiddleware()
    // mount it on the store
    const store = createStore(
        reducer,
        applyMiddleware(sagaMiddleware)
    )

    //then run the saga
    sagaMiddleware.run(rootSaga)
     
 

# watchers & workers
*  The main saga file is usually split into two different classes of sagas: watchers and workers

*  Watcher saga's see every action that is dispatched to the redux store, if it matches that action they are told to handle, they assign it to the worker saga.

# Example
    //Watcher Saga
    export function* watchGetProducts() {
        yield takeEvery(actions.GET_ALL_PRODUCTS, getAllProducts)
    }
    
    //Worker Saga
    export function* getAllProducts(){
        const products = yield call(api.getProducts)
        yield put(actions.receiveProducts(products))
    } 

# More Advanced Example

    //Watcher Saga
    export function* watchCheckout() {
        while(true) {
            yield take(actions.CHECKOUT_REQUEST)
            yield call(checkout)
        }
    }

    //Worker Saga
    export function* checkout() {
        try{
           const Cart = yield select(getCart)
           yield call(api.buyProducts, cart)
           yield put(actions.checkoutSuccess(cart))
        }catch(error){
           yield put(actions.checkoutFailure(error))
        }
    }

# Saga Helpers

* takeEvery - takes every matching action and runs the instructed saga, can run concurrent tasks.

      function* watchAction() {
          yield takeEvery('ACTION', workerSagaToRun)
      }

* takeLatest - takes every matching action and runs the instructed saga, but cancels any previous saga task if it is still running

       function* watchLastAction() {
           yield takeLatest('ACTION', workerSagaToRun)
       }

# Effect Creators
* Each effect creator returns a plain javascript object and does not perform any execution

* The execution is performed by the middleware during the iteration process.

* The middleware examines each Effect description and performs the appropriate action.

* call - runs a function, if it returns a promise, pauses the saga until the promise is resolved

* put - dispatches an action

        function* effects() {
            let result = yield call(fnToRun, optionalArgsToPassToFn)
            yield put(actionToDispatch(result))
        }

* Others: fork, select, race, spawn, join, cancel

# Testing
The effect creators return JS objects, so in the unit tests you can simply test each value yielded by your saga
function with equality comparison.

     //Application
     import { call } from 'redux-saga/effects'
  
     function* fetchProducts() {
         const products = yield call (Api.fetch, '/products')
         // ...
      }

      //Test
      import { call } from 'redux-saga/effects'
      import Api from '...'

      //expects a call instruction
      assert.deepEqual(
          iterator.next().value,
          call(Api.fetch, '/products'),
          "fetchProducts should yield an Effect call (Api.fetch,
          './products'}"
      )

# The Saga Generator Function to be tested

    const CHOOSE_COLOR = 'CHOOSE_COLOR';
    const CHANGE_UI = 'CHANGE_UI';
    const CHOOSE_NUMBER = 'CHOOSE_NUMBER';
    const DO_STUFF = 'DO_STUFF';

    const chooseColor = (color) => ({
        type: CHOOSE_COLOR,
        payload: {
           color,
        },
     });

    const chooseNumber = (number) => ({
        type: CHOOSE_NUMBER,
        payload: {
            number,
        },
    });

    const changeUI = (color) => ({
        type: CHANGE_UI,
        payload: {
            color,
        },
     });

     const doStuff = () => ({
         type: DO_STUFF,
     });

     function* changeColorSaga(){
         const action = yield take(CHOOSE_COLOR);
         yield put(changeUI(action.payload.color));
     }

     function* doStuffThenChangeColor() {
         yield put(doStuff());
         yield put(doStuff());
         const action = yield take(CHOOSE_NUMBER);
         if action = yield take(CHOOSE_NUMBER);
         if action.payload.number % 2 === 0) {
             yield put(changeUI('red'));
         } else {
             yield put(changeUI('blue'));
         }
     }

# Testing the Saga Generator Function

     const gen = changeColorSaga();
  
     assert.deepEqual(
         gen.next().value,
         take(CHOOSE_COLOR),
         'it should wait for a user to choose a color'
     );

     const color = 'red';
     assert.deepEqual(
         gen.next(chooseColor(color)).value,
         put(changeUI(color)),
         'it should dispatch an action to change the ui'
     );

     assert.deepEqual(
         gen.next().done,
         true,
         'it should be done'
     );



     
