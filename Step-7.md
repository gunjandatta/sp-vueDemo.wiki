### [[Previous Step|Step 6]]

### List Component
The list component will render a bootstrap table, based on the selected view.

#### View Enumerator
Let's create an enumerator to store the view types.

**./src/components/list.vue**
```
<template>
  <div v-if="items == null">
    <Spinner text="Loading the data..." />
  </div>
  <div v-else-if="items.length == 0">
    <Alert v-bind:type="viewType" content="No data exists..." />
  </div>
  <div v-else>
    <h1>View {{ viewType }}</h1>
    <Table v-bind:rows="items" v-bind:columns="table1Columns" v-if="viewType == 1" />
    <Table v-bind:rows="items" v-bind:columns="table2Columns" v-if="viewType == 2" />
  </div>
</template>

<script src="./list.ts"></script>
```

**./src/components/list.ts**
```
import { Components } from "gd-sprest-bs";
import { Alert, Spinner, Table } from "gd-sprest-bs-vue";

// View Types
export const ViewTypes = {
    View1: 1,
    View2: 2
};

export default {
    components: { Alert, Spinner, Table },
    props: {
        items: { type: Array },
        viewType: { type: Number }
    },
    data: () => {
        return {
            alertType: Components.AlertTypes.Info,
            table1Columns: [
                {
                    name: "FName",
                    title: "First Name"
                },
                {
                    name: "Title",
                    title: "Last Name"
                },
                {
                    name: "Address",
                    title: "Address"
                }
            ] as Array<Components.ITableColumn>,
            table2Columns: [
                {
                    name: "Title",
                    title: "Full Name",
                    onRenderCell: (el, column, item) => {
                        // Render the full name
                        el.innerHTML = [item.FName || "", item.Title || ""].join(" ");
                    }
                },
                {
                    name: "Address",
                    title: "Address"
                }
            ] as Array<Components.ITableColumn>,
        };
    }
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
The source code will import the custom _List_ template. We will also load the data from the DataSource. Lastly, we will update the code to use the _ViewTypes_ enumerator we just created.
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

### List Template
We will create a basic template, and render the bootstrap table in the source code.

**./src/components/list.vue**
```vue
<template>
    <div ref="list"></div>
</template>

<script src="./list.ts"></script>
```

**./src/components/list.ts**
The _render_ method will contain the logic for rendering the component. We will need to render a spinner when loading data, an alert if no data exists or a table based on the selected view passed into the component. We will use Vue's _watch_ configuration to re-render the component as its properties change.
```ts
import { Components } from "gd-sprest-bs";
import { IMainItem } from "../ds";

/**
 * View Types
 */
export enum ViewTypes {
    View1 = 1,
    View2
}

/**
 * List
 */
export default (() => {
    let el: HTMLElement = null;
    let items: Array<IMainItem> = null;

    // Method to render the table
    let render = (view) => {
        // See if data exists
        if (items == null) {
            // Data is still being loaded
            Components.Spinner({
                el,
                text: "Loading the data..."
            });
            return;
        }

        // See if no items exist
        if (items.length == 0) {
            // Render an empty message
            Components.Alert({
                el,
                content: "No data exists...",
                type: Components.AlertTypes.Info
            });
            return;
        }

        // See if this is the second view
        if (view == ViewTypes.View2) {
            // Render the second view
            Components.Table({
                el,
                rows: items,
                columns: [
                    {
                        name: "Title",
                        title: "Full Name",
                        onRenderCell: (el, column, item: IMainItem) => {
                            // Render the full name
                            el.innerHTML = [item.FName || "", item.Title || ""].join(" ");
                        }
                    },
                    {
                        name: "Address",
                        title: "Address"
                    }
                ]
            });
            return;
        }

        // By default render the first view
        Components.Table({
            el,
            rows: items,
            columns: [
                {
                    name: "FName",
                    title: "First Name"
                },
                {
                    name: "Title",
                    title: "Last Name"
                },
                {
                    name: "Address",
                    title: "Address"
                }
            ]
        });
    }

    // Return the configuration
    return {
        props: {
            items: { type: Array },
            view: { type: Number }
        },
        watch: {
            items: (newValue, oldValue) => {
                // Update the items
                items = newValue;

                // Clear the element
                el.innerHTML = "";

                // Render the component
                render(this.view);
            },
            view: (newValue, oldValue) => {
                // Clear the element
                el.innerHTML = "";

                // Render the component
                render(newValue);
            }
        },
        mounted() {
            // Save the reference to the element
            el = this.$refs["list"];

            // Set the items
            items = this.items;

            // Render the component
            render(this.view);
        }
    };
})();
```

### Demo
The output of the app will display the bootstrap table. When clicking on the views, the table will be updated.

[[https://github.com/gunjandatta/sp-vueDemo/blob/master/images/step7.png|alt=step 7]]

### [[Next Step|Step 8]]