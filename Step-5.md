### [[Previous Step|Step 4]]

# Components
Now that we have our dev environment setup and configured, we will create vue templates to separate the various components that make up the application.

### App Template (./src/app.vue)
We will update the app template to separate the current header/main/footer elements to be their own template/component.

```vue
<template>
    <div class="bs">
        <Header />
        <Main />
        <Footer />
    </div>
</template>

<script src="./app.ts"></script>
```

#### App Template Source Code (./src/app.ts)
We will create a separate code file for the app template. This will give us the intelliense when coding the logic.

```ts
import Footer from "./components/footer.vue";
import Header from "./components/header.vue";
import Main from "./components/main.vue";

/**
 * App
 */
export default {
    components: {
        Footer, Header, Main
    }
}
```

### Header/Footer Templates
The header/footer templates will show a simple example of displaying a bootstrap navbar.

**./src/components/header.vue**
```vue
<template>
    <header ref="header" />
</template>

<script src="./header.ts"></script>
```

**./src/components/header.ts**
```ts
import { Components } from "gd-sprest-bs";

/**
 * Header
 */
export default {
    mounted() {
        // Render a nav bar
        Components.Navbar({
            el: this.$refs["header"],
            brand: "App Header",
            type: Components.NavbarTypes.Dark
        });
    }
}
```

**./src/components/footer.vue**
```vue
<template>
    <footer ref="footer" />
</template>

<script src="./footer.ts"></script>
```

**./src/components/footer.ts**
```ts
import { Components } from "gd-sprest-bs";

/**
 * Footer
 */
export default {
    mounted() {
        // Render a nav bar
        Components.Navbar({
            el: this.$refs["footer"],
            brand: "App Footer",
            type: Components.NavbarTypes.Dark
        });
    }
}
```

### Main Template
The main template will be coded in the next step, so we will only need to set it up for the next step.

**./src/components/main.vue**
```vue
<template>
    <div ref="main">Main Section</div>
</template>

<script src="./main.ts"></script>
```

**./src/components/main.ts**
```ts
export default { }
```

### Demo
The output of the app will display the header/footer nav bars, with the "Main Section" text displayed.

[[https://github.com/gunjandatta/sp-vueDemo/blob/master/images/step5.png|alt=step 5]]

### [[Next Step|Step 6]]