### [[Previous Step|Step 9]]

# Demo

### Build the Solution
Run `npm run build` to build the `vue-demo-app.js` output file.

[[https://github.com/gunjandatta/sp-vueDemo/blob/master/images/build-solution.png|alt=build solution]]

### Copy the Assets
Access the SharePoint site, based on our configuration we will go to the `/sites/demo` site collection. Access the `Site Assets` library, and create a `VueJS` folder. Copy the files to this folder.

[[https://github.com/gunjandatta/sp-vueDemo/blob/master/images/copy-assets.png|alt=copy assets]]

### Deploy the Solution
Ensure you are in `Classic Mode`, if you are testing this in a SharePoint Online environment.

#### Install the Core
Press `F-12` to access the browser's developer tools, and access the `Console` tab. First we will reference the library, next we will install the core library and finally add the list.

1. `var s = document.createElement("script"); s.src = "/sites/demo/siteassets/vuejs/vue-demo-app.js"; document.head.appendChild(s);`
2. `VueJSDemo.Configuration.CoreLib.install();`
3. `VueJSDemo.Configuration.List.install()`

[[https://github.com/gunjandatta/sp-vueDemo/blob/master/images/install-core.png|alt=install core]]

#### Test Page
View the `dialog.aspx` page to view the solution. You should see an empty message first. After adding data to it, you should see the table.

**No Data**

[[https://github.com/gunjandatta/sp-vueDemo/blob/master/images/test-page-empty.png|alt=test page no data]]

**With Data**

[[https://github.com/gunjandatta/sp-vueDemo/blob/master/images/test-page.png|alt=test page]]

### Demo

#### Ribbon Link
Type in `VueDemo.RibbonLink.install()` to install the ribbon link. Refresh the page and you will see the ribbon link in the top bar. When clicking on it, the data will be displayed in a modal dialog.

[[https://github.com/gunjandatta/sp-vueDemo/blob/master/images/ribbon-link-install.png|alt=ribbon link install]]

[[https://github.com/gunjandatta/sp-vueDemo/blob/master/images/ribbon-link.png|alt=ribbon link]]

[[https://github.com/gunjandatta/sp-vueDemo/blob/master/images/ribbon-link-dialog.png|alt=ribbon link dialog]]

#### WebPart

[[https://github.com/gunjandatta/sp-vueDemo/blob/master/images/wp-install.png|alt=install webpart]]

[[https://github.com/gunjandatta/sp-vueDemo/blob/master/images/wp-add.png|alt=add webpart]]

[[https://github.com/gunjandatta/sp-vueDemo/blob/master/images/wp.png|alt=webpart]]

### Uninstall the Solution

[[https://github.com/gunjandatta/sp-vueDemo/blob/master/images/uninstall.png|alt=uninstall]]
