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
Pr Templates uses html file extension.
