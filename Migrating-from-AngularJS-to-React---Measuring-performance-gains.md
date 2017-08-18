* AngularJS - https://guptag.github.io/js-frameworks/AngularJS/examples/angularjs-perf-test/index.html ([Source](https://github.com/guptag/js-frameworks/tree/master/AngularJS/examples/angularjs-perf-test))
* React + Redux - https://guptag.github.io/js-frameworks/Redux/examples/redux-perf-test/index.html ([Source](https://github.com/guptag/js-frameworks/tree/master/Redux/examples/redux-perf-test))
* React + Mobx - https://guptag.github.io/js-frameworks/Mobx/examples/mobx-perf-test/index.html ([Source](https://github.com/guptag/js-frameworks/tree/master/Mobx/examples/mobx-perf-test))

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
* State tree can be easily traced/monitored as actions are playing out in the UI.
* No magic in the framework/library. Everything is explicit and easy to debug.
* React/Redux is very fast compared to ng1.

## Choke-Points in very large apps
* Designing the state tree can be tricky in large apps (data normalization, avoiding depth).
* Getting the right balance between Connected Components Vs Pure components. 
* New bottleneck would be "mapStateToProps".
* Code would be very verbose with all the actions and state changes. One simple example might be that every ajax call will need to fire pending, updated, error/success states. This can quickly become cumbersome in larger apps. (may not be bad as the pattern would be the same across the app).
* More towards functional programming, might seems alien to developers with Object Oriented background.

 
***

# Mobx

![image](https://mobx.js.org/docs/flow.png)

## Core Concepts

### Observable state, Computed Values
```
class TodoList {
    @observable todos = [];
    @computed get unfinishedTodoCount() {
        return this.todos.filter(todo => !todo.finished).length;
    }
}
```

### Actions
```
@action
updateTodo() {
this.todos[0] = {
    title: "Take a walk",
    completed: false
};

```

### Reactions

```
@observer
class TimerView extends React.Component {
    render() {
        return (<button onClick={this.onReset.bind(this)}>
                Seconds passed: {this.props.appState.timer}
            </button>);
    }

    onReset () {
        this.props.appState.resetTimer();
    }
};
```
OR

```
/* a function that observes the state */
autorun(function() {
    console.log("Completed %d of %d items",
        todoStore.completedCount,
        todoStore.todos.length
    );
});

```

## Pros
* No need to normalize the data and no hard rules on how to structure the data.
* Programmers with Object Oriented background would prefer Mobx. 
* Porting services/view models from legacy ng1 application would be lot more straight forward.


## Choke-Points in very large apps
* Observable data structures for lists and map. Data must be converted to json (via .toJS()) to use with lodash's utility libraries.
* May have a higher memory footprint in large apps.
* Lots of promise chains can make it less performant. Every handler needs to wrapped with @action and reactions will be triggered for every promise chain handler.
* Mobx synchronously triggers reactions whenever an observable property is changed, this can cause lot of performance bottlenecks. (enforcing strict mode right from the beginning helps with this issue).

