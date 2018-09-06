# Plugin

The framework is based on plugins. There is no *main* code for a website.

A plugin is used if a route (see *route* page) handled by the plugin is called (by an other page/route, or directly by the user).

Here a correct architecture of a plugin:

```
controller\
  UsersController.php [REQ]
external\
  Export.php
model\
  UsersModel.php
view\
  html\
    users\
      login.html
      signup.html
  js\
    file.js
  css\
    file.css
  strings\
    english.str [REQ]
routes.rt [REQ]
```

The file with `[REQ]` are required.

## Controller

The controller folder is required. In this folder, a file must exist for each controller handled by the plugin. For example, if our plugin handle the routes `users/login`, `users/logout` and `users/signup`, only a file corresponding to `users` is required.

**Naming**: **U**sersController.php
The file name must begins with the controller's name with an upper first letter.

**Content**: Each controller file must contains a class with the name of the file ( `UsersController` ). This class extends Controller and functions with the actions names must be implemented.

For example, `UsersController.php`:

```
class UsersController extends Controller {

  protected function action_login() {
    // ...
  }

  protected function action_signup() {
    // ...
  }

  protected function action_logout() {
    // ...
  }
}
```
The naming of the functions are essential (the corresponding function is called by `Controller` with the requested action).

## External

This folder must contains a single `Export.php` file. This file contains functions that can be called by others plugins (or by itself). In this file must be a class named Export_*plugin_name*. For example if our plugin is `users_plugin`, we will have:
```
class Export_users_plugin {

  public static function connect($params) {
    // ...
  }

  public static function disconnect($params) {
    // ...
  }
  
  public static function isConnected($params) {
    // ...
  }

  public static function getCurrentUser($params) {
    // ...
  }
}
```

There is no obligation for the name of the functions. But each function must be **static** and accept a **single parameter** that is an array of parameters.
For example, instead of `public static function connect($pseudo, $password)`, `public static function connect($params)` ($params[0] will be the pseudo and $params[1] the password).
**This must be improved.**

Calling a function can be done everywhere: `Plugins::callFunction('users_plugin', 'connect', $pseudo, $password);`.

This function allows to call every function in `Export` files by giving the plugin's name. This time, the parameters doesn't need to be in an array (they must not in fact).

## Model

The ̀model` folder contains the database classes. The naming is the same as the controller (but with "model" instead).

```
class UsersModel extends Database {
  
  public function addUser($pseudo, $password) {
    // ...
  }
  
  public function getUser($pseudo, $password) {
    // ...
  }
}
```

There is no obligation in the names of the functions. The functions are not called by `Database`, so the class doesn't needs to extends Database. `Database` allows to get an instance of the database (PDO instance) by `$this->getInstance();`.

**PDO is strongly recommended** with **prepared statements** to have a better security against SQL injection.

We can get an instance of the model class by doing `Plugins::getModel('users_plugin', 'users');` or if we are in the current controller `$this->getModel();`.

## View

In this folder, the html files must be named with the **action**, and in a folder with the name of the **controller**. The file doesn't need to exist.

`js` and `css` folders can be created if we need to add css or JavaScript to our page. There is no naming convention. To include a css to a page, this must be done in the controller: `$this->addScript('script.js');` or `$this->addStyle('style.css');`.

It is recommended to **avoid useless scripts/css** in pages (the user will have less to download). It means that a script used only by an action must be included only in this action.

The string folder contain the strings of the plugin. There must be the default language (english), and files for others languages. Every text must be in this file.
**Yet, only english is loaded, TODO!**

More on *view* page.
