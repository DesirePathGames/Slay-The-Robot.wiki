
# Project Structure

Below is an introductory rundown of the singletons and patterns that handle basic system architecture tasks such as data, messaging, and file handling in the framework. These perform simple but necessary functions used everywhere.

### Messaging

StR uses a standard global event bus via the Signals autoload (TODO link to godot docs for an event bus). Bar specific exceptions, the majority of global signals are defined and called from here.

In the case of UI, some imperative messaging is also handled by HandManager since many other places in the code wish to access the hand/card state. This generates and stores a back-reference to the Hand UI element on game load.

### FileLoader

Included in the framework is a utility script called FileLoader. By default Godot loads files from the project directory via load(). When you compile a game, everything in the project is thrown into a single executable file. This is fine for simple projects, however this has significant limitations in my opinion, as data and assets should be differentiated from code where possible and by including them in the build, you defeat the purpose of human readable files. By externalizing data assets, whatever game you make is significantly easier for users to edit or provide data driven mods for such as adding new cards/enemies/characters etc without having to decompile the game.

Instead, a folder hidden to godot via .gdignore (TODO link to ignoring files in godot docs) called external is included in the project directory, and the location of this directory is determined on game load by FileHandler. When running the game from the editor, this will be the project's directory. In compiled builds, this will be the executable's directory where the game was installed and the contents of that external folder should be copied over into the build's directory for the game to load them.

For images, animations, and json, you would simply run FileLoader.load_x("external/..."), passing in a partial file path and the game will prefix the path with the base directory, load things accordingly, and then cache them.

This file handling system is of course completely optional. To change it simply replace FileLoader calls with Godot's internal load() calls and change texture paths to use "res://<path>" again.

For more information on how all of this is managed, see [Mod Support](#Mod-Support)

### Scripts and Scenes Singletons

These store hard coded references to any kind of PackedScenes or script paths that can be referenced in other parts of the code base, in order to reduce technical debt by using global constants. It's not pretty but it beats magic strings and constants everywhere. It's mostly used for generating configuration data and dynamically generated UI components.

### Random

StR uses seed based RandomNumberGenerators rather than simple calls to the global rng. This in theory ensures deterministic behavior across the core game. As a result some random functions like shuffling arrays, drafting cards, and other random number related tasks are defined here. Each random method is passed in an existing RandomNumberGenerator which is preserved between rolls. Some of this behavior may be extracted into various actions if you're so inclined.

### ActionHandler

ActionHandler is the core of game, handling most game related behavior by passing in Actions into them. For further details, see the [Action Handler](#Action-Handler) section.

# Data Management

### Global

The Global singleton maintains the schema, data store, and general game utility related methods of the game. Functions for adding test data and using id lookups of data are defined in Global. Storing the player's current run data (PlayerData) (link to player data) and generating some types of data are also handled here.

### Test and Production Data

GlobalTestDataGenerator and GlobalProdDataGenerator are used to generate data that is used by the game. Generally speaking it's much easier to generate data using code and export it to be loaded back in, than to mess with JSON files directly. It's strongly recommended to use these 

A large amount of test data to showcase the framework has already been provided in GlobalTestDataGenerator


## SerializableData

StR uses lightweight data objects extending from Resource as its primary method of storing configuration and entity data. More specifically, they extend from SerializableData, a custom Resource class developed to provide additional support for object reflection and JSON (de)serialization.

As an additional note, if you wish to expand the interface of these data objects, make sure to include the @export flag to a property otherwise it will not be serialized/duplicated properly.

### Schema

The Global singleton maintains several tables for the purposes of managing the game's internal schema. This is used to map file loads/exports and make data generation way less of a headache through the register_rod() method. If you add a new data type to the game, make sure to add it to Global.SCHEMA following the format provided.

### Data Taxonomies:

To give a general idea, in StR data objects fall into 3 rough categories of usage, depending on the write-ability of the data type. Bar some exceptions, these objects will almost always either be created from or stored in the Global singleton except for embedded objects which by definition are not. Obtaining these is usually done via getter or a factory/prototype method.

**Read only**: These objects only have 1 instance at a time, created once on startup from external configs and data generation methods. Each of these objects has a unique string object_id, used to convert the string to the actual object itself via a getter in Global. Classes such as ConsumableData, StatusEffectData, and RestActionData fall under this type. As a general convention, avoid storing references to these anywhere except in Global. Storing references to them in UI components is also fine provided you do so in a read only capacity. These are obtained via Global.get_x_data(object_id) methods.

**Prototype**: The most common data type, following the [Prototype Pattern](https://en.wikipedia.org/wiki/Prototype_pattern) and extending from the PrototypeData base class. Enemies, cards, player data, and artifacts are all prototyped, as they come from a single reference object which is duplicated to make more. The type of prototype is defined by the object_id, while the individual instances are differentiated by object_uid. While you can be a bit loose with storing read only object references above, you should *NEVER* store references to the original version of a prototype anywhere *except* Global. Instead store it by object_id. Instances can be freely stored and edited wherever, which should be referenced via object_uid. These instances are typically created from Global.get_x_from_prototype(object_id) methods.

**Mutable**: Objects which are freely mutated and don't fit into the above 2 categories. PlayerData, ProfileData, and UserSettingsData are example of a mutable data object. Filters and CardPlayRequest are mutable non-serialized data objects which follow similar patterns.

### Embedded Data

SerializableData/PrototypeData can also be embedded inside another SerializableData. That child object is considered "owned" by that object and will be converted into an embedded JSON object on save, and then completely generated as a new object on subsequent load. This means the object reference *will* break and will do so in a way that will be extremely hard to debug. As such, an embedded object should **never** have an object reference stored in more than one place. Instead, use a the embedded object's object_id or object_uid to reference them externally.

Important to note is that object embedding requires a pre-processing step on game start using some reflection hackery. 

### Player Data

Player data is a bit of a weird one. It's a prototype instance representing a character, stored as a single instance in Global.

### Profile and Settings Data
