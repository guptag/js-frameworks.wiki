React - A library for creating user interfaces. 
You can think this as V in MVC.
Combines DOM generation and display logic
Biggest shift React proposes is Building components (instead of splitting logic between templates and view models)..Templates are underpowered (syntactic sugars for looping, conditionals etc).

React Component - Tight unit between View and Display logic and loosely coupled with other components (with full power javascript)


``` script
/** @jsx React.DOM */
var TodoList = React.createClass({
  render: function() {
    var createItem = function(itemText) {
      return <li>{itemText}</li>;
    };
    return <ul>{this.props.items.map(createItem)}</ul>;
  }
});
var TodoApp = React.createClass({
  getInitialState: function() {
    return {items: [], text: ''};
  },
  onChange: function(e) {
    this.setState({text: e.target.value});
  },
  handleSubmit: function(e) {
    e.preventDefault();
    var nextItems = this.state.items.concat([this.state.text]);
    var nextText = '';
    this.setState({items: nextItems, text: nextText});
  },
  render: function() {
    return (
      <div>
        <h3>TODO</h3>
        <TodoList items={this.state.items} />
        <form onSubmit={this.handleSubmit}>
          <input onChange={this.onChange} value={this.state.text} />
          <button>{'Add #' + (this.state.items.length + 1)}</button>
        </form>
      </div>
    );
  }
});
React.renderComponent(<TodoApp />, mountNode);

```

JSX is a preprocessor to let you define the virtual dom with html like syntax.

What makes React awesome - It's key design decision to re-render the whole app with every update.
Building UIs are hard because of lots of state which can be changed by several unrelated events (ajax requests, event handlers, timer code etc).

React components describe the UI at any point of time

No magical data binding, no need of model dirty checking, no explicit dom operations

Virtual DOM and Events (optimized for performance and memory footprint)

Components not templates; Re-render, don't mutate; Virtual DOM is simple and fast;

Virtual DOM - Web worker and Node.js

