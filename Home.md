# Welcome to the pr-templates wiki!

Here we will explain how to use Pr Templates with Express in Node.js. 

## Features 

* Conditionals
* Iteration ( for loops )
* Modularity ( using "include" function )
* Automatic caching ( This ensures that the code runs super fast, caching is enabled in production mode ) 

## Installation

To install Pr Templates in your node.js Project, run the command below on your terminal

 `npm i perthite-2`

Don't be surprised by the fact that we named it perthite-2 on npm; This template engine was previously named perthite, 
but now we wan't to use the name 'pr templates'

## Integrating Pr Templates with Express

Firstly, you need to make sure that you installed it using npm. 

Here is how to import Pr Templates in node js

`import { engine } from "../index";`

After importing the engine, add these lines of code:

```
import { engine } from "../index";

app.engine('html', engine);
app.set('view engine', 'html');
app.set('views', 'views');

app.get("/", function (req, res) {
    res.render("index", { message: "Hello" });
});



```

> [!NOTE]
> Pr Templates uses html file extension, and it basically extends on the html syntax. 
> However, jinja extension can also work very well and it has great text highlighting.

## Displaying dynamic data

To display dynamic data, you use the curly braces, {{ data }}. 
Here is an example below. Remember, the data is passed as a parameter when calling the render function.

```
<div>{{ username }}</div>
```
If you want to use dynamic data on the property or style of an html element, you use JavaScript syntax ${data}
For example:

```
<div class="${data}">Hello World</div>
```

## Conditionals

For conditionals, we use JavaScript these keywords: if, else if, else, end_if. 
Here is an example below

```
{% if(name === "Octavia") %}
    <div>This is Octavia</div>
{% else if(name === "Chriss") %}
    <div>This is Chriss</div>
{% else %}
    <div>This is a guest</div>
{% end_if %}
```


## Iteration

We use for loops for iterating through arrays. 
Both 'for of' and traditional JavaScript for loops can work with Pr Templates.

### Here is how to use for of loop

```
<nav>
    {% for(let page of pages) %}
        <div>{{ page }}</div>
    {% end_for %}
</nav>
```

### Here is how to use a traditional JavaScript for loop

```
<nav>
    {% for(let i=0; i < pages.length; i++) %}
        <div>{{ pages[i] }}</div>
    {% end_for %} 
</nav>
```