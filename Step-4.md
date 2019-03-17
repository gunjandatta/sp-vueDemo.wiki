### [[Previous Step|Step 3]]

# Dev Environment

Let's create the basic files and run the webpack dev server, so we can see the application being built as we code it.

### Create Home Page (./index.html)
The webpack-dev-server will load this file by default. We will create an element to render the application to, and load the script file. The source location can be found in the `webpack.config.js` file.

```html
<html>

<head>
    <title>VueJS Demo Application</title>
</head>

<body>
    <div id="app"></div>
    <script src="dist/app.js"></script>
</body>

</html>
```

### Main Source File (./src/index.ts)
The main entry point of the application. We will render a basic vue template.

```ts
```

#### Main VueJS Template (./src/app.vue)

```vue
```

### [[Next Step|Step 5]]