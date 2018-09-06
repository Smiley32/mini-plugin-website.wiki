# Global Overview

This part will describe how the framwork handle links and how the plugin system works.

When an users request a link, it will looks like `website.com/aController/anAction`. This url is rewritten to something like `website.com?controller=aController&action=anAction`. It correspond to the route `aController/anAction`.

First, the framework needs to call the right plugin. A file `plugins/order.plg` contains each plugins in a certain order. Every plugin that's used in the website **must be** in this file. Each entry is the name of the plugin in a line (the name must be exactly the same as the plugin's folder).

Each plugin must have a `plugins/my_plugin/routes.rt` file. This file contains all the _routes_ handled by this plugin. When a route is requested, the framework looks in the `routes.rt` of each plugins to know if the route is handled by the current plugin. If it is, the framework load the **controller** file corresponding to the requested controller. With our example, the file `plugins/my_plugin/controller/AControllerController.php` file is requested (see *plugin* page for naming conventions).