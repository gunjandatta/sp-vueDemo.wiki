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

### VueJS TypeScript Support (./src/vue-shim.d.ts)
In order to import `.vue` files, we need to create this interface.

```ts
declare module "*.vue" {
    import Vue from "vue";
    export default Vue;
}
```

### Main Source File (./src/index.ts)
The main entry point of the application. We will render a basic vue template, to the target element defined in the index.html file.

```ts
import Vue from "vue";
import App from "./app.vue";

// Render the app
new Vue({
    el: "#app",
    render: h => h(App)
});
```

#### Main VueJS Template (./src/app.vue)
The app template will display basic elements for now. We will update it in the next step. _Notice that the class of the main element is 'bs', which is required for the gd-sprest-bs library. It applies the bootstrap styling to elements with a parent containing the 'bs' class._

```vue
<template>
    <div class="bs">
        <header>Header</header>
        <div ref="main">Main</div>
        <footer>Footer</footer>
    </div>
</template>

<script>
export default {}
</script>
```

### Run Dev Server
Run the `npm run serve` command to start the dev server. A browser should open up and load the default page, displaying the header/main/footer text.

[[https://github.com/gunjandatta/sp-vueDemo/blob/master/images/devServer.png|alt=dev server]]


### [[Next Step|Step 5]]