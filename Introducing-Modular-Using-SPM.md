## Dependencies Manager

There are many kinds of methods to import your library from Dependencies manager such as Carthage, Cocoapods, Accio, Swift Package Manager, or manually

What is Dependencies manager? ... is a collection of software tools that automates the process of installing, upgrading, configuring, and removing computer programs. _definition from wiki_

One of the great things about iOS development is the wide range of third-party libraries available to use. If you’ve tried some of these libraries, you know the value of using someone else’s code instead of reinventing the wheel.

With so many libraries available, managing dependencies can get tricky. That’s where dependency managers come in.

1. Carthage
Carthage is a simple dependency manager for macOS and iOS, created by a group of developers from GitHub and supports iOS 8 or later.
Dependency managers perform some handy functions, including:

* > Simplifying and standardizing the process of fetching third-party code and incorporating it into your project. Without this tool, you’d do this by manually copying source code files, dropping in pre-compiled binaries or using a mechanism like Git submodules.
* > Making it easier to update third-party libraries in the future. Imagine having to visit each dependency’s GitHub page, download the source, and place it into your project every time there’s an update.
* > Selecting appropriate and compatible versions of each dependency you use. For instance, manually adding dependencies can get tricky when they depend on one another or share another dependency.

2. Cocoapods
CocoaPods adds complexity to the app development and the library distribution processes:

* > Libraries must create, update and host Podspec files. App developers must write their own if none exist for a library they wish to use.
* > When adding pods to a project, CocoaPods creates a new Xcode project with a target for each individual pod, plus a workspace to contain them. You have to use the workspace and trust that the CocoaPods project works. You also have to maintain those extra build settings.
* > CocoaPods uses a centralized Podspecs repository. This can disappear or become inaccessible, causing problems.

3. Swift Package Manager
The Swift Package Manager is a tool for managing the distribution of Swift code.

* > It doesn’t support sharing already built binaries, only the source code of your packages
* > SPM supports adding source code to frameworks, but not resources like images or other data files.

Let's Code!

