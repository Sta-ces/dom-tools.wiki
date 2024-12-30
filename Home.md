# Documentations dom-tools.js
## Getting Started
### Implement the tools in my project
To use this file on your project, you have two simple options: 
1. Download the file and put it in your project structure (recommended)
2. Use the CDN link `https://cdn.jsdelivr.net/gh/Sta-ces/dom-tools/tools.min.js`
In your HTML head tag, add a script tag before all other script tags with your path or the link in the _src_ attribute: 
```HTML
<script src='[path-file | cdn-link]'></script>
```
### Using JavaScript Tools in Your Project

If you have successfully included `dom-tools.js` in your HTML `<head>` section, all JavaScript code written afterward will have access to its methods and properties.  

You can use any provided method directly. For example:

```javascript
// Example: Using the 'getQuery' method to select an element
let paragraph = getQuery('.classname > p');

// Example: Adding a click event listener using 'action'
paragraph.action('click', () => {
    console.log('Paragraph clicked!');
});
```
The tools are designed to simplify DOM manipulation and enhance JavaScript functionality with intuitive methods and extensions.
## Reference

### Global Methods

#### `getElId(id)`
- **Description**: Fetches an element by its `id`.
- **Parameters**:  
  - `id` (string) — The `id` of the element.  
- **Returns**: The corresponding DOM element or `null` if not found.
- **Example**:
  ```javascript
  let myElement = getElId('my-element-id');
  console.log(myElement); // Logs the element or null if not found
  ```

#### `getQuery(query)`
- **Description**: Fetches the first element matching the CSS selector.
- **Parameters**:  
  - `query` (string) — The CSS selector string.  
- **Returns**: The first matching DOM element or `null` if not found.
- **Example**:
  ```javascript
  let firstParagraph = getQuery('p');
  console.log(firstParagraph.textContent);
  let paragraphChild = firstParagraph.getQuery('span');
  console.log(paragraphChild.textContent);
  ```

#### `getQueries(query, toArray = false)`
- **Description**: Fetches all elements matching the CSS selector.
- **Parameters**:  
  - `query` (string) — The CSS selector string.  
  - `toArray` (boolean) — Converts the result to an array (optional).  
- **Returns**: A `NodeList` or array of elements.
- **Example**:
  ```javascript
  let allParagraphs = getQueries('p', true);
  allParagraphs.forEach(paragraph => console.log(paragraph.textContent));
  ```

#### `random(max, min = 0)`
- **Description**: Generates a random integer between `min` and `max`.
- **Parameters**:  
  - `max` (number) — The maximum value.  
  - `min` (number) — The minimum value (default is 0).  
- **Returns**: A random integer.
- **Example**:
  ```javascript
  let randNum = random(100, 50); // Random number between 50 and 100
  console.log(randNum);
  ```

#### `clog(msg)`
- **Description**: Logs a message to the console.
- **Parameters**:  
  - `msg` (string) — The message to log.
- **Example**:
  ```javascript
  clog('Hello, world!');
  ```

---

### HTMLElement Prototype Extensions

#### `action(event, callback, options = false)`
- **Description**: Adds an event listener to one or several elements.
- **Parameters**:  
  - `event` (string) — The event type.  
  - `callback` (function) — The function to execute.  
  - `options` (boolean or object) — Optional parameters for the listener.  
- **Returns**: The `callback` function.
- **Example**:
  ```javascript
  getQuery('#my-button').action('click', () => console.log('Button clicked!'));
  // or
  action('load', () => console.log('Window loaded!'));
  ```

#### `click(callback, options = false)`
- **Description**: Adds a `click` event listener.
- **Parameters**:  
  - `callback` (function) — The function to execute.  
  - `options` (boolean or object) — Optional parameters for the listener.  
- **Returns**: The `callback` function.
- **Example**:
  ```javascript
  getQuery('#my-button').click(() => alert('Button was clicked!'));
  ```

#### `scrollSmooth(duration = 1000, stopDistance = 100)`
- **Description**: Smoothly scrolls to the target element or a node list when clicked.
- **Parameters**:  
  - `duration` (number) — The animation duration in milliseconds.  
  - `stopDistance` (number) — Offset from the target's position.  
- **Usage**:
  ```javascript
  getQuery('a[href="#section"]').scrollSmooth();
  // or
  getQuery('a[data-href="#section"]').scrollSmooth();
  ```
#### `filterSearch(options, callback)`
- **Description**: Filters child elements of a container based on input.
- **Parameters**:  
  - `options` (object) — Configuration options including:
    - `models` (HTMLElement) — The parent container with child elements to filter.  
    - `classfilter` (string, default: `"filter-search"`) — Class used to identify elements to filter.  
    - `symbols` (boolean, default: `true`) — Whether to ignore special symbols in filtering.  
    - `action` (string, default: `"keyup"`) — Event type to trigger the filter.  
    - `msg` (string, default: `"No Result"`) — Message to display when no results are found.  
    - `tag` (string, default: `"li"`) — HTML tag used for the "no result" message.  
  - `callback` (function) — Function to execute after filtering.  
- **Returns**: None.
- **Example**:
  ```javascript
  getQuery('#search-box').filterSearch({
    models: getElId('list-container'),
    msg: 'No items found!'
  });
  ```

#### `classList`
- **Description**: Accessor for manipulating classes on all elements in the list.  
- **Methods**:  
  - `add(className)` — Adds a class to all elements.  
  - `remove(className)` — Removes a class from all elements.  
  - `toggle(className)` — Toggles a class on all elements.  
  - `contains(className)` — Checks if any element contains the class.  
  - `replace(oldClass, newClass)` — Replaces a class with a new one on all elements.
- **Example**:
  ```javascript
  let items = getQueries('.list-item');
  items.classList.add('highlight');
  ```