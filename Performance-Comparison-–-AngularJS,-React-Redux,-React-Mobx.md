* AngularJS - https://guptag.github.io/js-frameworks/AngularJS/examples/angularjs-perf-test/index.html ([Source](https://github.com/guptag/js-frameworks/tree/master/AngularJS/examples/angularjs-perf-test))
* React + Redux - https://guptag.github.io/js-frameworks/Redux/examples/redux-perf-test/index.html ([Source](https://github.com/guptag/js-frameworks/tree/master/Redux/examples/redux-perf-test))
* React + Mobx - https://guptag.github.io/js-frameworks/Mobx/examples/mobx-perf-test/index.html ([Source](https://github.com/guptag/js-frameworks/tree/master/Mobx/examples/mobx-perf-test))

# What do we measure

* Switching Views - Scenarios where the initial view is rendered and then replaced with new set of dom elements as user interacts with the page. (like switching views, virtual scroll, paging through long lists etc)
* Adding elements - Add new items to the page and see how each frameworks fares as the page grows bigger and bigger (infinite scrolling scenarios that add elements but never removes the old ones).
* Partial Updates - After adding bunch of elements, constantly make partial updates to the UI. (like presence updates, price/volume changes)
* Deleting elements.

# Switching Views

## AngularJS (base line)

**Initial Render**
![image](https://user-images.githubusercontent.com/1994225/29185462-2b531024-7dbe-11e7-8152-7ba561c3b5b0.png)

**Replace**
![image](https://user-images.githubusercontent.com/1994225/29185540-5a36fc8e-7dbe-11e7-86d0-214953187665.png)

![image](https://user-images.githubusercontent.com/1994225/29185693-e4e85468-7dbe-11e7-91d4-cea9ed7ab139.png)

![image](https://user-images.githubusercontent.com/1994225/29185739-0c1f4f50-7dbf-11e7-9a8d-7969704407dc.png)

## Redux

**Initial Render**
![image](https://user-images.githubusercontent.com/1994225/29185966-d6f6b33a-7dbf-11e7-9962-42caf79582a7.png)

**Replace**
![image](https://user-images.githubusercontent.com/1994225/29185985-eaa03870-7dbf-11e7-8514-1f77df009ac2.png)

![image](https://user-images.githubusercontent.com/1994225/29186010-0608aa34-7dc0-11e7-83ff-f8c2828ded60.png)

![image](https://user-images.githubusercontent.com/1994225/29186059-245f636a-7dc0-11e7-8d6a-c853df9c9475.png)

## Mobx

**Initial Render**
![image](https://user-images.githubusercontent.com/1994225/29186315-e5dacf2a-7dc0-11e7-96a3-913c0fdbd50a.png)

**Replace**
![image](https://user-images.githubusercontent.com/1994225/29186324-f4873be4-7dc0-11e7-9349-596817286ae2.png)

![image](https://user-images.githubusercontent.com/1994225/29186341-0c362d40-7dc1-11e7-9092-5164b1b647a6.png)

![image](https://user-images.githubusercontent.com/1994225/29186379-2760e038-7dc1-11e7-99eb-b18ce7760948.png)



***


# Updates

## AngularJS
![image](https://user-images.githubusercontent.com/1994225/29186788-4d46f386-7dc2-11e7-9ce6-04f6c6645453.png)

## Redux
![image](https://user-images.githubusercontent.com/1994225/29186830-7543d642-7dc2-11e7-93b6-b1dd58bc3ab2.png)

## Mobx
![image](https://user-images.githubusercontent.com/1994225/29186926-d138c37c-7dc2-11e7-974a-5eafe2d22b1e.png)



***

# Redux

## How it works

![Flow](https://camo.githubusercontent.com/9de527b9432cc9244dc600875b46b43311918b59/68747470733a2f2f73332e616d617a6f6e6177732e636f6d2f6d656469612d702e736c69642e65732f75706c6f6164732f3336343831322f696d616765732f323438343739302f415243482d5265647578322d657874656e6465642d7265616c2d6465636c657261746976652e676966)

## Core Concepts

### Single State Tree(single source of truth)
```
{
  todos: [{
    text: 'Eat food',
    completed: true
  }, {
    text: 'Exercise',
    completed: false
  }],
  visibilityFilter: 'SHOW_COMPLETED'
}
```

### Actions (state is only read-only)
```
{ type: 'ADD_TODO', text: 'Go to swimming pool' }
{ type: 'TOGGLE_TODO', index: 1 }
{ type: 'SET_VISIBILITY_FILTER', filter: 'SHOW_ALL' }
```

### Reducers (pure functions that update the state in immutable way)
```
function visibilityFilter(state = 'SHOW_ALL', action) {
  if (action.type === 'SET_VISIBILITY_FILTER') {
    return action.filter
  } else {
    return state
  }
}

function todos(state = [], action) {
  switch (action.type) {
    case 'ADD_TODO':
      return state.concat([{ text: action.text, completed: false }])
    case 'TOGGLE_TODO':
      return state.map(
        (todo, index) =>
          action.index === index
            ? { text: todo.text, completed: !todo.completed }
            : todo
      )
    default:
      return state
  }
}

function todoApp(state = {}, action) {
  return {
    todos: todos(state.todos, action),
    visibilityFilter: visibilityFilter(state.visibilityFilter, action)
  }
}
```

### Connected UI Components

React-Redux library provides a Higher order React component which automatically listens for `store.subscribe(listener)` events and triggers a render. 

![screenshot_smartselect_2017-08-10-13-01-46](https://user-images.githubusercontent.com/1994225/29190013-70d9faea-7dcd-11e7-9c52-34ed9ac23255.png)



## Pros
* Redux pattern forces developers to think hard on the schema of the state tree.  
* Patterns will be consistent across the codebase (at the cost of verboseness).
* We can easily trace/monitor how the state tree is changing as the actions are played out in the UI.
* No magic in the framework/library. Everything is explicit and easy to debug.
* React/Redux is very fast compared to ng1.

## Choke-Points in very large apps
* Designing the state tree.
* Getting the right balance between Connected Components Vs Pure components. 
* New bottleneck would be "mapStateToProps".
* Code would be very verbose with all the actions and state changes. One simple example might be that every ajax call will need to fire pending, updated, error/success states. This can quickly become cumbersome in larger apps. (may not be bad as the pattern would be the same across the app).
* Need lot of discipline among developers to follow the patterns correctly.

 