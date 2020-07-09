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

<script>
import Footer from "./components/footer.vue";
import Header from "./components/header.vue";
import Main from "./components/main.vue";
export default {
    components: {
        Footer, Header, Main
    }
}
</script>
```

### Header Template
The header templates will render a bootstrap navbar.

**./src/components/header.vue**
```vue
<template>
  <Navbar brand="App Header" v-bind:type="navbarType" />
</template>

<script>
import { Components } from "gd-sprest-bs";
import { Navbar } from "gd-sprest-bs-vue";
export default {
  components: { Navbar },
  data: () => {
    return {
      navbarType: Components.NavbarTypes.Dark
    };
  }
};
</script>
```

### Footer Template
The footer templates will render a bootstrap navbar.

**./src/components/footer.vue**
```vue
<template>
  <Navbar brand="App Footer" v-bind:type="navbarType" />
</template>

<script>
import { Components } from "gd-sprest-bs";
import { Navbar } from "gd-sprest-bs-vue";
export default {
  components: { Navbar },
  data: () => {
    return {
      navbarType: Components.NavbarTypes.Dark
    };
  }
};
</script>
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