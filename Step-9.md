### [[Previous Step|Step 8]]

# SharePoint

### Main Entry Point
The main source file will need to be updated to include the initialization methods defined in the previous step. We will first detect if this is a SharePoint environment, otherwise keep the existing code for rendering the app in the dev environment.

#### Core Library
Since we are using the SharePoint Script-on-Demand (SP SOD) library, we will need to notify SP.SOD that the library has been loaded and to execute any waiting scripts.

#### Ribbon Link
We will create a blank page using the [minimal app template](http://dattabase.com/minimal-page-for-sharepoint-app-parts/). The initialization script will load the library, after the Script References are loaded.

**./pages/dialog.aspx**
```
<%-- The following 4 lines are ASP.NET directives needed when using SharePoint components --%>
<%@ Page Language="C#" %>
<%@ Register TagPrefix="Utilities" Namespace="Microsoft.SharePoint.Utilities" Assembly="Microsoft.SharePoint, Version=15.0.0.0, Culture=neutral, PublicKeyToken=71e9bce111e9429c" %>
<%@ Register TagPrefix="WebPartPages" Namespace="Microsoft.SharePoint.WebPartPages" Assembly="Microsoft.SharePoint, Version=15.0.0.0, Culture=neutral, PublicKeyToken=71e9bce111e9429c" %>
<%@ Register TagPrefix="SharePoint" Namespace="Microsoft.SharePoint.WebControls" Assembly="Microsoft.SharePoint, Version=15.0.0.0, Culture=neutral, PublicKeyToken=71e9bce111e9429c" %>

<!-- Required to be used in an App Part -->
<WebPartPages:AllowFraming runat="server" />

<html>

<head>
    <title></title>
    <meta name="WebPartPageExpansion" content="full" />

    <!-- SP References -->
    <script src="/_layouts/1033/init.js"></script>
    <script src="/_layouts/15/MicrosoftAjax.js"></script>
    <script src="/_layouts/15/sp.core.js"></script>
    <script src="/_layouts/15/sp.runtime.js"></script>
    <script src="/_layouts/15/sp.js"></script>
    <script src="/_layouts/15/sp.init.js"></script>
</head>

<body>
    <form runat="server">
        <!-- Required to make posts to SP -->
        <SharePoint:FormDigest runat="server" />

        <!-- Main -->
        <div id="vue-js-demo"></div>

        <!-- Initialize App -->
        <script type="text/javascript">
            // Wait for the SP references to be loaded
            window.addEventListener("load", function () {
                // Load the script
                var s = document.createElement("script");
                s.src = "./vue-demo-app.js";
                document.head.appendChild(s);

                // Wait for the script to be loaded, and initialize the app
                SP.SOD.executeOrDelayUntilScriptLoaded(function () { VueJSDemo.dialog(); }, "vue-demo-app");
            });
        </script>
    </form>
</body>

</html>
```

#### WebPart
The webpart initialization will render the app if the page is being displayed. When it's being edited, it will not render anything.

**./src/index.ts**
```
import { ContextInfo, Helper } from "gd-sprest";
import Vue from "vue";
import App from "./app.vue";
import { Configuration } from "./cfg";

// See if this is the SharePoint environment
if (ContextInfo.existsFl) {
    // Create a global variable for this app
    window["VueJSDemo"] = {
        // SharePoint Configuration
        Configuration,

        // Initializes the dialog page
        dialog: () => {
            // Render the app
            new Vue({
                el: "#vue-js-demo",
                render: h => h(App)
            });
        },

        // Creates the top ribbon link
        ribbon: () => {
            // Create the ribbon link
            Helper.RibbonLink({
                id: "vue-js-demo-link",
                title: "Vue Demo",
                onClick: () => {
                    // Display the app's dialog page in a modal dialog
                    Helper.SP.ModalDialog.showModalDialog({
                        showMaximized: true,
                        title: "Contacts",
                        url: "/sites/demo/siteassets/vuejs/dialog.aspx"
                    });
                }
            })
        },

        // Initializes the webpart
        webpart: () => {
            // Create an instance of the webpart
            Helper.WebPart.create({
                elementId: "wp-vue-demo",
                onRenderDisplay: (wpInfo) => {
                    // Render the app
                    new Vue({
                        el: wpInfo.el,
                        render: h => h(App)
                    });
                }
            })
        }
    };

    // Notify SharePoint that this library is loaded
    Helper.SP.SOD.notifyScriptLoadedAndExecuteWaitingJobs("vue-demo-app");
} else {
    // Render the app
    new Vue({
        el: "#app",
        render: h => h(App)
    });
}
```

### [[Next Step|Step 10]]