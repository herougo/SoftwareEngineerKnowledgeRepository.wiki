## Questions

1) [x] How do I write jQuery code that is testable without using a browser?
2) [ ] How do I break jQuery code into reusable, composable components?

## Answer to #1 (ChatGPT)

1) Separate business logic from jQuery
2) (Most Important IMO) Use a headless DOM (e.g. JSDOM)
3) Inject jQuery as a dependency
4) Wrap DOM access behind an interface (e.g. class)

```javascript
const { JSDOM } = require('jsdom');
const jquery = require('jquery');

const dom = new JSDOM(`
    <button id="btn"></button>
    <input id="input" />
    <div id="result"></div>
`);

const $ = jquery(dom.window);

// call your wiring function
wireUp($);

// simulate user interaction
$('#input').val('hello world');
$('#btn').click();

// assert result
console.log($('#result').text()); // "Valid"
```

## Answer to #1 (Google AI Results)

1) QUnit
