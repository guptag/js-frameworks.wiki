* AngularJS - https://guptag.github.io/js-frameworks/AngularJS/examples/angularjs-perf-test/index.html ([Source](https://github.com/guptag/js-frameworks/tree/master/AngularJS/examples/angularjs-perf-test))
* React + Redux - https://guptag.github.io/js-frameworks/Redux/examples/redux-perf-test/index.html ([Source](https://github.com/guptag/js-frameworks/tree/master/Redux/examples/redux-perf-test))
* React + Mobx - https://guptag.github.io/js-frameworks/Mobx/examples/mobx-perf-test/index.html ([Source](https://github.com/guptag/js-frameworks/tree/master/Mobx/examples/mobx-perf-test))

# What do we measure

* Switch Views - Scenarios where the view is rendered initially and replaced with the new set of dom elements as user interacts with the view. (like virtual scroll, paged views of long lists etc)
* Add elements - Add new items to the page and see how each frameworks fares as the page grows bigger and bigger (infinite scrolling scenarios that add elements but never removes the old ones).
* Updates - After adding bunch of elements, constantly make partial updates to the UI. (like presence updates, price/volume changes)
* Delete elements.

## Switching Views

### AngularJS (base line)

**Initial Render**
![image](https://user-images.githubusercontent.com/1994225/29185462-2b531024-7dbe-11e7-8152-7ba561c3b5b0.png)

**Replace**
![image](https://user-images.githubusercontent.com/1994225/29185540-5a36fc8e-7dbe-11e7-86d0-214953187665.png)

![image](https://user-images.githubusercontent.com/1994225/29185693-e4e85468-7dbe-11e7-91d4-cea9ed7ab139.png)

![image](https://user-images.githubusercontent.com/1994225/29185739-0c1f4f50-7dbf-11e7-9a8d-7969704407dc.png)

### Redux

### Mobx

## Adds

## Updates

## Deletes


# Redux

# Mobx


 