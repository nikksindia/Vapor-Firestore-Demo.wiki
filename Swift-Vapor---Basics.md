Now we can use swift as a language of backend and eliminate need of any specific backend language and IDE.

### Getting Started::
After installing HOMEBREW and VAPOR on your system, you can start cloning existing templates to create a new project using swift vapor. Here are some steps to get started with::

- `$ vapor new Hello --api` -> creates new project with api template(handle HTTP operation)
- `$ vapor xcode` -> installs all the dependencies using SPM(swift package manager) and creates a Xcode project for you.
- `$ vapor build` -> build the application from terminal
- `$ vapor xcode` -> run application from terminal
- `$ vapor clean` -> clean your project in case of any problem with SPM
- Now you will see 'Hello World' app running on the port 8080 (http:localhost:8080)

### SPM(Swift Package Manager)::
     The Swift Package Manager (SPM for short) is used for building your project's source code and dependencies. It's a similar idea to Cocoapods, Ruby gems, and NPM.

### Package Manifest::
          The first place SPM looks in your project is the package manifest. This should always be located in the root directory of your project and named Package.swift.

### Dependencies::
     Dependencies are other SPM packages that your package relies on. All Vapor applications rely on the Vapor package, but you can add as many other dependencies as you want.
           When you add a dependency to your package, you must next signal which targets depend on the newly available modules.
>  "Anytime you modify the package manifest, call vapor update to effect the changes."

### Targets::
     Targets are all of the modules, executables, and tests that your package contains .Most Vapor apps will have three targets, although you can add as many as you like to organize your code.
     Each target declares which modules it depends on. You must add module names here in order to import them in your code. A target can depend on other targets in your project or any modules exposed by packages you've added to the main dependencies array.

> "Executable targets (targets that contain a main.swift file) cannot be imported by other modules. This is why Vapor has both an App and a Run target. Any code you include in App can be tested in the AppTests."

### File Structure::
In general, any vapor project has following important parts:

* **Controllers:** Controllers are great way of grouping together application logic. Most controllers have many functions that accept a request and return some sort of response.
* **Model:** The Models folder is a great place to store your Content structs or Fluent Models.
* **boot.swift:** This file contained a function which will be called after your application is booted but before it actually runs. We can do the things here which we want to happen before each launch.
* **configure.swift:** This file contains a function that receives the config, environment, and services for your application as input. This is a great place to make changes to your config or register services to your application.
* **routes.swift**: This file contains a function for adding routes to your router. You can create as many methods as you want to further organize your code. Just make sure to call them in this main route collection.
* **Public Folder:** This folder contains any public files that will be served by your app. This is usually images, style sheets, and browser scripts. Whenever Vapor responds to a request, it will first check if the requested item is in this folder. If it is, it skips your application logic and returns the file immediately. For example, a request to `localhost:8080/favicon.ico` will check to see if Public/favicon.ico exists. If it does, Vapor will return it.