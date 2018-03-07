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

# Examples
    //Watcher Saga
    export function* watchGetProducts() {
        yield takeEvery(actions.GET_ALL_PRODUCTS, getAllProducts)
    }
    
    //Worker Saga
    export function* getAllProducts(){
        const products = yield call(api.getProducts)
        yield put(actions.receiveProducts(products))
    } 
