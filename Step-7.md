### [[Previous Step|Step 6]]

### List Component
The list component will render a bootstrap table, based on the selected view.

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

### Demo
The output of the app will display the bootstrap table. When clicking on the views, the table will be updated.

[[https://github.com/gunjandatta/sp-vueDemo/blob/master/images/step7.png|alt=step 7]]

### [[Next Step|Step 8]]