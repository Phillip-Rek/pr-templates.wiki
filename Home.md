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

## Includes

When including pr templates files, we need to add the file extension. 
Also, we need to use absolute path instead of a relative path.
Here is how to include a Pr Template file

```
{% include("./views/parts/index.html") %}
```

## Reusable code / Templates / Functions

Pr Templates supports code re-usability to avoid repeating yourself. 
In programming, we use functions to avoid repeating ourselves. 

Just like in JavaScript programming, Pr Templates has functions. 
However, the keyword we use for instead of the function keyword is 'template'

Here is an example of how to use templates in Pr Templates.

```
{% template navBar(pages) %}
    <nav>
        {% for(let page of pages) %}
            <a href="${page.url}">{{ page.name }}</a>
        {% end_for %} 
    </nav>
{% end_template %}
```

In the above example, we declared a template or a function called 'navBar', 
which receives an array of pages as an argument.

> [!IMPORTANT]
> The function/template will not run unless you call it and pass the parameters

Here is how to call the above function

```
{% call: navBar([{ name: "Home", url: "/" }, { name: "About", url: "about" }]) %}
```

This is basically JavaScript, except of the call keyword. 
The 'call' keyword is important because without it you'll have an error. 
The call keyword is made for calling templates, but it's not made for calling functions passed 
in the render function.

## Comments

Pr Templates uses html comments. 

```
<!-- this is a comment -->
```