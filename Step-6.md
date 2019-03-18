### [[Previous Step|Step 5]]

# Main Component
The main component will display a bootstrap table. Since we are going to build this out in our dev environment, we will need to create a datasource file with dummy data. Once we have this data, we use it in our main component. The main component will have a sidebar which will allow the user to switch views. This demo will display contact data in a table, so we will need to store the first/last name of a person, with a note field to store their address.

### Static Variables (./src/strings.ts)
A 'strings.ts' file will be created to store static values. This will help with making updates to their values w/out causing bugs. As a simple example, we will define the main list name.

```ts
// App Configuration
export default {
    MainListName: "Demo Contacts"
}
```

### Data Source (./src/ds/index.ts)
The main index file will be used to control what components to export. In this case, we will be exporting the DataSource constant and IMainItem interface. The DataSource will contain the methods for getting the source data, for the dev and SharePoint environment. The IMainItem interface will be referenced in the _List_ component we create in the next step, and is used for intellisense purposes.

```ts
export * from "./ds";
export * from "./ds.d.ts";
```

#### Main Item Interface (./src/ds/ds.d.ts)
The main item interface will extend the "List Item Query" object. This will provide the available intellisense of a SharePoint list item, but we will need to add the custom fields to it. Since we are storing data in a SharePoint list, we will use the "Title" field to store the last name. Custom fields (FName and Address) will need to be created. We will define the _SharePoint Configuration_, after we create the templates.

```ts
import { Types } from "gd-sprest";

/**
 * Main Item
 */
export interface IMainItem extends Types.SP.IListItemQuery {
    Address: string;
    FName: string;
    Title: string;
}
```

#### Test Data (./src/ds/data.ts)
Now that we have the interface for the main item defined, we can create some sample data to show in the table. This data will be references in the DataSource _ds.ts_ file.

```ts
/**
 * Test Data
 */
export const TestData = {
    Main: [
        { FName: "John", Title: "Smith", Address: "123 Main St.\nReston, VA. 11111" },
        { FName: "Jane", Title: "Smith", Address: "123 Main St.\nReston, VA. 11111" },
        { FName: "Bob", Title: "Gordon", Address: "9 West 1st St.\nArlington, VA. 22222" },
        { FName: "George", Title: "Watson", Address: "10 H St.\nWashington, DC. 33333" },
        { FName: "Linda", Title: "Kennedy", Address: "910 Main St.\nReston, VA. 11111" }
    ]
}
```

#### Load Main Items (./src/ds/ds.ts)
The datasource will be setup to query data from a SharePoint list. Logic will be included to detect if this is the dev environment, and return the test data instead.

```ts
import { ContextInfo, List } from "gd-sprest";
import Configuration from "../strings";
import { TestData } from "./data";
import { IMainItem } from "./ds.d";

/**
 * Data Source
 */
export const DataSource = {
    // Main Data
    Main: {
        // Method to get the main data
        get: (): PromiseLike<Array<IMainItem>> => {
            // Return a promise
            return new Promise((resolve, reject) => {
                // See if this is the SharePoint environment
                if (ContextInfo.existsFl) {
                    // Query the main list in the current web
                    List(Configuration.MainListName).Items().query({
                        OrderBy: ["Title", "FName"],
                        Select: ["Title", "FName", "Address"]
                    }).execute(
                        // Success
                        items => {
                            // Resolve the promise
                            resolve(items.results as any);
                        },

                        // Error
                        msg => {
                            // Log
                            console.error("Error: The main list '" + Configuration.MainListName + "'")
                        }
                    )
                }
                // Else, this is the dev environment
                else {
                    // Resolve the promise with the test data
                    resolve(TestData.Main as any);
                }
            });
        }
    }
}
```

### Main Template
The main template will be updated to display a side bar and table displaying the selected view. The table will be created in the next step, so for now we will display the selected view from the sidebar. The vue template will reference a `data` variable, which will be set in the `main.ts` source code.

**./src/components/main.vue**
We will bind the _view_ variable from the source code to display in the main area.
```vue
<template>
    <div class="container-fluid">
        <div class="row">
            <div class="col-md-2 d-none d-md-block bg-light sidebar" ref="sidebar">
            </div>
            <div class="col-md-10 ms-sm-auto main" ref="main">
                <div>{{ view }}</div>
            </div>
        </div>
    </div>
</template>

<script src="./main.ts"></script>
```

**./src/components/main.ts**
The _view_ variable is defaulted in the _data_ configuration. Updating the value will automatically update the component.
```ts
import { Components } from "gd-sprest-bs";

/**
 * Main
 */
export default (() => {
    // Return the configuration
    return {
        data: () => {
            return {
                view: "View 1"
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
                        onClick: (item) => {
                            // Update the selected view
                            this.view = item.title;
                        }
                    },
                    {
                        title: "View 2",
                        onClick: (item) => {
                            // Update the selected view
                            this.view = item.title;
                        }
                    }
                ]
            })
        }
    };
})();
```

### Demo
The output of the app will display the sidebar and selected view. Clicking on the nav items will update the selected view.

[[https://github.com/gunjandatta/sp-vueDemo/blob/master/images/step6.png|alt=step 6]]

### [[Next Step|Step 7]]