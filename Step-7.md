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
The main template will be updated to load the data and pass them to the custom _List_ template.

**./src/components/main.vue**
We will add the custom _List_ template, and bind the items and selected view to it.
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
The source code will import the custom _List_ template. We will also load the data from the DataSource.
```
import { Components } from "gd-sprest-bs";
import { DataSource } from "../ds";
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
            // Load the data
            DataSource.Main.get().then(items => {
                // Update the items
                this.items = items;
            });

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