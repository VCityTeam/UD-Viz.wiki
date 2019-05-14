# Making generic demos and modules

Since the number of modules in the project has significantly increased, it would be useful to hav a generic Demo class which handles the module management (adding a module to the web page, showing / hiding it when necessary, cf. [issue 25](https://github.com/MEPP-team/UDV/issues/25)). That is the role of the two classes presented here.

# BaseDemo

The goal of the `BaseDemo` class is to simplify the management of the modules. Instead of copy-pasting ~100 lines of code to create the 3D view, and then adding manually each module in the HTML page, you can instanciate a `BaseDemo` object. It represents a demo web page with no modules (expect **temporal**, which can hardly be dissociated from the 3D view). Modules can be added after the creation of the object with the method `addModule`. When called, this method will create a button in the HTML page to enable or disable the module view.

## Implementing a Demo with `BaseDemo`

Implementing a Demo can be done with few lines of code. We will se here how it's done. An example of implementation can be found under the folder `examples/DemoBaseDemo`.

### Instanciating the object

The `BaseDemo` class must first be imported. It is located under the path `src/Utils/BaseDemo/js/`. The first lines of a demo script should look like this :

```javascript
import { BaseDemo } from '../../src/Utils/BaseDemo/js/BaseDemo.js'

let baseDemo = new BaseDemo();
```

### Initializing iTowns

The constructor has no effect, it will just initialize member variables. The initialization of the 3D view is done by the following line :

```javascript
baseDemo.appendTo(document.body);
```

This line will append some HTML to the body of the DOM. It will also initialize iTowns related objects, which you can access as properties of the base demo :

```javascript
baseDemo.view;  // itowns view (3d scene)
baseDemo.extent;  // itowns extent (city limits)
baseDemo.renderer; // The renderer provided by THREE.js
baseDemo.controls; // itowns' PlanarControls (camera controller)
```

### Loading a config file and adding modules

To load a config file (which must be JSON file), `BaseDemo` provide an async method :

```javascript
baseDemo.loadConfigFile('./Config.json');
```

The result will be stored ad `baseDemo.config`. As the method is async, you can either await it or wait for the promise to resolve with `then`. After the configuration file is loaded, modules can be added to the demo. Note that the **temporal** module is already loaded.

```javascript
baseDemo.loadConfigFile('./Config.json').then(() => {
    //Loading the 'about' module
    const about = new udvcore.AboutWindow();
    baseDemo.addModule('About', 'about', about);

    /* probably other modules ... */
}
```

Two things are important here : first, it is your duty to create the module. You can only pass instanciated objects as parameter to the `addModule` method. Second, the method signature takes 3 parameters (actually it's 4, with an optional parameter). These parameters are :

|Name|Type|Description|
|----|----|-----------|
|`moduleName`|`string`|A unique name for the module. It will be used for instance as text for the button responsible of enabling / disabling the module view.|
|`moduleId`|`string`|A unique string representing the identifier of the module. It cannot contains spaces, as it will be used to generate unique HTML ids for some elements.|
|`moduleClass`|`ModuleView` or similar|The class representing the module view. Please note that the `BaseDemo`'s goal is to manage module views (visual interfaces for the modules), not the pure logic. `moduleClass` has to implement some methods in order to work, which we'll cover in the next section|

## Module view requirements

## Detailed specification

# ModuleView

## Implementing a module view with `ModuleView`

## Details specifications