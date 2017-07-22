AnCUI is a JavaScript (ECMAScript 2015) library that can be used for rich-data presentation. The implementation of the library adheres to the [Anemic Components](./Home) principles.

#### What is rich-data presentation?

Rich-data presentation focuses more on revealing the **relationships** hidden in the **complexities** of data. It has little to do with drawing dashboards that consist of pie charts, bar charts, etc.

As such, AnCUI is not a charting library, even though it can be used to create charts.

# Library Structure

AnCUI consists of three parts:
* Core
* Intents
* Pipeline

## Core

Core provides the basic primitives (ellipses, rectangles, lines, etc.) that are used to make components. It also contains code for dealing with the DOM.

Within the context of a component, the primitives are referred to as `visuals`.

`Visuals` are the basic primitives that are combined to make an element of a component. For example, a `bars` component is made up of several `rectangle` visuals.

## Intents

Intents provides the side-effects that we inject into our components.

The intents dictate how our component behaves. Each intent perform one, and only one, action.

There are two general types of intents, _data_ intents and _effect_ intents. The majority of intents are currently effect intents.

From an implementation perspective, intents are functions, that when called, return an object. The returned object MUST have an `action` function that receives an array of `visuals` as its parameter.

**Examples of intents:**
* $x - Sets the x value of the visuals
* $y - Sets the y value of the visuals
* $yOffset - Sets the y-distance between the visuals
* $xOffset - Sets the x-distance between the visuals
* $ryOffset - Sets the vertical offset of the ellipses
* $rxOffset - Sets the horizontal offset of the ellipses
* $maxDiameter - Scales the width and height based on the value of the largest ellipse
* etc.

**Internals of Intents**

Each intent is a function that returns an `Object`. The `Object` consists of the following parts:

```js
{
  type: {String} - this should be set to "effects"
  name: {String} - the name of your intent
  data: {Object} - specific to your intent.
  action(visuals) {
    // Do one thing here. Something magical perhaps.
  }
}
```

Here are some examples of existing _effect_ intents.

The code for the `$noop` intent:

```js
/**
 * @method $noop
 * @param {Callback} callback - An optional callback that is called when
  the action parameter is triggered for the action.
 */
function $noop(callback) {
  return {
    type: "effects",
    name: "noop",
    data: null,
    action(visuals) {
      if ($isTruthy(callback)) {
        callback();
      }
    }
  };
}
```

The code for the `$yOffset` intent:

```js
/**
  Sets the y-distance between the visuals
  @method $yOffset
  @param {Number} data - the vertical offset amount
  @returns {Object}
*/
function $yOffset(data) {
  return {
    type: "effect",
    name: "yOffset",
    data,
    action(visuals) {
      let [first, ...rest] = visuals;
      let y = first.$y() + first.$height() + data;

      rest.forEach(v => {
        v.$y(y);
        y = y + data + v.$height()
      });
    }
  };
}
```

As a convention, intents begin with a _$_ and typically accept only one parameter.

## Pipeline

The pipeline represents the rendering logic, and the actual anemic components.

The pipeline code is found in: `/lib/ancui-pipeline.js`

To create a component, use the `container(id, callback, parentElement)` method.

Example:
```js
container("some-id", _ => {
  //Calls to the anemic components
  _.bars(...)
})
```

The anemic components (`bars`, `ellipses`, `connectingLines`), are bound to a `__$visuals` object. This is the underscore (\_) that is passed into the container's callback (i.e. `_`.bars).

Finally, the container is responsible for calling the `__renderPipleline(...)` function.

### Using Anemic Components

The anemic components are called within the `container` function's callback. The callback is an anonymous functions that accepts the `__$visuals` on which the components are currently bound.

There are currently three anemic components:
* bars
* ellipses
* connectingLines.

Each of the components accept two parameters, data (provided by the `$data` intent), and an array of side-effects (i.e. the effect intents described above).

### $data intent

The `$data` intent is a special intent. It accepts an Array of values and a target attribute.

```js
/**
 * @method $data
 * @param {Array} values - an array of values (e.g [1,4,5,8])
 * @param {String} targetAttr - the attribute to which the data is applied. (e.g. width, height, radius, etc.)
 * @returns {Object}
 */
function $data(values, targetAttr = null) {
  // stuff...
}
```

The `targetAttr` argument is used by some effect intents to limit their use to specific components.

Example:
```js
var ex4EllipsesData2 = $data([50, 25, 60, 10, 100], "diameter");
```

The `$ryOffset` effect intent, can only be used on `$data` that has the `diameter` `targetAttr`. This makes sense, since the`$ryOffset` is only really meaningful on the `_.ellipses` component.
