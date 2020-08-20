The project is organized into a few different directories (also called folders) and has somewhat of a regular structure. 

At the base of the project, there will be a lot of folders and files. Many of these are for the GitHub workflow and project defining project attributes such as `.gitattributes`, `.gitignore`, `README.md`, and more. Many of the files and folders are generated and ignored by the git repository. This includes `Library`, `Temp`, `Obj`, and more (they are all defined in the [.gitignore](https://github.com/nicholas-maltbie/PropHunt/blob/master/.gitignore) file). 

# Hierarchy
Here is the hierarchy of folders and what they are for

* `Assets` - Main unity assets and project
  * `Material` - Materials for the project, may be subdivided as the project becomes more complicated
  * `Models` - Storage for all models in the project
    * `BlendFiles` - Blender editable versions of meshes
    * `FbxFiles` - FBX export versions of files (easier for most computers to use and more compressed
  * `Prefabs` - Collection of all 'prefabs' which are groups of objects that have a pre-defined set of attributes and behaviors (such as a player or movable create, etc...) 
    * `Characters` - Predefined, human or autonomous controlled characters in the project
    * `Environment` - Defined prefabs for populating the environment and scenes
    * `UI` - Defined sections for user interface such as screens and intractable elements
  * `Scenes` - Any scenes for the project (think main menu, map 1, map 2, testing range, etc...)
  * `ScriptableObjects` - Material and shader instructions for objects
  * `Scripts` - Scripts and C# code for the project
    * `Authoring` - Authoring components to create entities and components from a UnityEditor GameObject
    * `Client` - Client side Code
    * `Generated` - Generated Code
    * `Mixed` - Client and Server Code
    * `Server` - Code executed on the server
    * `UI` - Code for user interface management and commands
  * `Textures` - Any art or textures (as image files) for the project
* `Packages` - Packages used by unity and their versions

# Coding and Scripts

The scripts folder is the most complicated as it contains almost all the code the the project. This scripts folder has all of the code and is divided into a few main sections
* `Authoring`
* `Client`
* `Server`
* `Mixed`

There is also Generated code but we will never edit that code as it is generated as part of the NetCode unity package and not meant to be edited by us humans. Authoring will generate entities with components from user editable game objects. Client is for client side code. Server is for server side code. and Mixed is for client and server code. For more information about Components, Entities, and Systems, see the [DOTS Overview](https://github.com/nicholas-maltbie/PropHunt/wiki/DOTS-and-NetCode) wiki page. 

Within Client and Server directories, there is a sub directory for `Components` and `Systems`. Components are data associated with an object while systems are parts of code that do things.

Mixed is the far more interesting section as this is data that is passed between client and server as well as systems that are executed on both the client and server. This includes a directory for the following:
* `Commands` - Commands to pass data between client and server
* `Components` - Components simulated on both client and server (think player view, shared materials, etc...)
* `Generated` - Generated NetCode for objects within the Mixed section
* `Systems` - Systems shared between client and server (like character movement prediction)
* `Utility` - Utility functions that are useful across multiple systems. 

For more information about the implemented systems and project information, see the [DOTS Systems](https://github.com/nicholas-maltbie/PropHunt/wiki/DOTS-Systems) page.


