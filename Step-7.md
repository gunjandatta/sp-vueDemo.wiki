### [[Previous Step|Step 6]]

### List Component
The list component will render a bootstrap table, based on the selected view.

#### View Enumerator
Let's create an enumerator to store the view types.

**./src/components/list.vue**
```
/**
 * View Types
 */
export enum ViewTypes {
    View1 = 1,
    View2
}
```

#### Main Template
The main template seems like a good place to load the data. We will need to pass the items to the custom list template to render a bootstrap table. The main template will need to be updated to include the _List_ component, which will bind attributes for the table and selected view.

**./src/components/main.vue**
```
<template>
    <div class="container-fluid">
        <div class="row">
            <div class="col-md-2 d-none d-md-block bg-light sidebar" ref="sidebar">
            </div>
            <div class="col-md-10 ms-sm-auto main" ref="main">
                <List v-bind:items="items" v-bind:view="view" />
            </div>
        </div>
    </div>
</template>

<script src="./main.ts"></script>
```

**./src/components/main.ts**
Import the list vue template and reference it in the configuration's components property. We will update this component to reference the _ViewTypes_ enumerator we just created.
```
import { Components } from "gd-sprest-bs";
import { ViewTypes } from "./list";
import List from "./list.vue";

/**
 * Main
 */
export default (() => {
    // Return the configuration
    return {
        components: {
            List
        },
        data: () => {
            return {
                items: null,
                view: ViewTypes.View1
            };
        },
        mounted() {
            // Render the sidebar navigation
            Components.Nav({
                el: this.$refs["sidebar"],
                isVertical: true,
                items: [
                    {
                        title: "View 1",
                        onClick: () => {
                            // Update the selected view
                            this.view = ViewTypes.View1;
                        }
                    },
                    {
                        title: "View 2",
                        onClick: () => {
                            // Update the selected view
                            this.view = ViewTypes.View2;
                        }
                    }
                ]
            })
        }
    };
})();
```
### [[Next Step|Step 8]]