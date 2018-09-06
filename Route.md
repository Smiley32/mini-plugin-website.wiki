# Route

In this framework, a route is composed by a **controller** and an **action** and is written `controller/action`.

A **route** may be called by an user when he wants to request a page (for example `users/login`) but a route can also be called by an other. For example, if we want to have the login form inserted in the navbar, we could have a route `page/index` called by the user, and in this route, a route `nav/top` is included and in it a route `users/login` included (see how in *view* page).

This mechanism allows to call a route instead of a plugin, so it's easy to create a new plugin to override the display of an other.

Yet a route must always looks like `controller/action` but it could be great to be able to do `controller` (without action) and `controller/action/something` (maybe..).