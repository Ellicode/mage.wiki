Mage applications are located in the `apps` folder.

To create your own app:

1. **Create a folder** inside the `apps` directory.
2. Name the folder using your app’s **scheme**, for example:
   `com.example.app`

> [!TIP] 
> Use your team name or organization in the middle section for uniqueness
3. Duplicate the `template` folder for a default boilerplate to start from.

> [!NOTE]
> Make sure you’re running the **development server** (`npm run dev`) to enable **hot-reloading** when you save changes.

---

## Configuring `application.json`

After cloning the template, update the `application.json` file to define your app’s identity and behavior. This file contains metadata like the app name, supported intents, icon, and more.

Here’s an example showing what to change:

```diff json
{
-   "name": "App Template",
+   "name": "My example app!",

-   "description": "Template for creating new Mage apps",
+   "description": "Example app created for the wiki",

    "version": "1.0.0",

-   "author": "Your Name",
+   "author": "Ellicode",

-   "appScheme": "template",
+   "appScheme": "com.example.app",

    "icon": {
        "type": "lucide-icon",
        "name": "AppWindow",
        "color": "#4287f5"
    },

    "intents": [
-       {
-           "name": "Template",
-           "type": "menu",
-           "description": "App template",
-           "src": "@/TemplateApp.vue",
-           "intentScheme": "com.example.template.open",
-           "aliases": ["template", "app"],
-           "regexPatterns": ["^template\\s+app$"]
-       }
+       {
+           "name": "My example app",
+           "type": "menu",
+           "description": "Example app test",
+           "src": "@/ExampleApp.vue",
+           "intentScheme": "com.example.app.test",
+           "aliases": ["example", "app"]
+       }
    ]
}
```

---

## Registering Your App in `registry.json`

To make your app available in Mage’s search bar, add its scheme to `registry.json`:

```diff json
{
    "installedApps": [
        "com.ellicode.music",
        "com.ellicode.calculator",
        "com.ellicode.weather",
        "com.ellicode.timer",
        "com.ellicode.notes",
+       "com.example.app"
    ],
    "permissions": {}
}
```

---

## ✅ All Set!

Your app is now ready! Try launching Mage and search for `example` — your app should appear in the search bar.
