# Usage
---


Like any other library, **Temme** is just as shy and needs to be invited to your project first.
After adding Temme to your project, simply visualize an HTML skeleton in your head and describe it as a javascript object.


### Example for the browser

Let's take the following HTML snippet as a starting point:

```html
<!-- The element we want to append the skeleton to. -->
<div id="target"></div>
```

Say, we want to output the same as Emmet would if given the following instructions: `(h1.heading-1.bold>({Interesting title.}))+(hr)+(div.container>(p{Some random text}))+hr`

Theoretically, that should output the following HTML skeleton:

```html
<h1 class="heading-1 bold">Interesting title.</h1>
<hr>
<div class="container">
    <p>Some random text</p>
</div>
<hr>
```

**Temme**'s equivalence of that would be:

```js
{
    childNodes: [
        {
            name: 'h1',
            classes: ['heading-1', 'bold'],
            content: {
                value: 'Interesting title.'
            }
        },
        {
            name: 'hr'
        },
        {
            name: 'div',
            classes: ['container'],
            childNodes: [
                {
                    name: 'p',
                    content: {
                        value: 'Some random text.'
                    }
                }
            ]
        },
        {
            name: 'hr'
        }
    ]
}
```

Now that you've managed to describe the skeleton as a javascript object, simply tell **Temme** to do its thing.

```js
const
    // The element that's going to host the skeleton.
    target = document.getElementById('target'),

    // The javascript object describing the skeleton.
    hierarchy = {
        childNodes: [
            {
                name: 'h1',
                classes: ['heading-1', 'bold'],
                content: {
                    value: 'Interesting title.'
                }
            },
            {
                name: 'hr'
            },
            {
                name: 'div',
                classes: ['container'],
                childNodes: [
                    {
                        name: 'p',
                        content: {
                            value: 'Some random text.'
                        }
                    }
                ]
            },
            {
                name: 'hr'
            }
        ]
    };

// Temme, go for it.
Temme.parse(hierarchy, target);
```

And simply, just like that, the resulting HTML is the following:

```html
<div id="target">
    <h1 class="heading-1 bold">Interesting title.</h1>
    <hr>
    <div class="container">
        <p>Some random text</p>
    </div>
    <hr>
<div>
```

For more examples, have a look at [this sandbox file](https://github.com/EOussama/temmejs/blob/master/tests/sandbox/index.html) and [this HTML example](https://github.com/EOussama/temmejs/blob/master/examples/index.html).


### Example for a node environment.

Example of a node environment.
As simple and straightforward as we saw on the browser's side of things, the only difference is how we access Temme, and that's by requiring it.

```js
// es5
var Temme = require('path/to/temme');

// es6
import Temme from 'path/to/temme';

// As for the usages, it remains just as in the browser.

// The host element.
var target = document.createEelement('div');

// The hierarchy.
var hierarchy = {
    classes: ['red']
}

// Telling Temme to do its thing.
try {

    Temme.parse(hierarchy, target);
}
catch (e) {

    console.error(e.name, e.message);
}
```