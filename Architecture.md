### Architecture of the .NET Micro Framework
The .NET Micro Framework consist of several loosely coupled layers that leverage and build upon one another to form the complete framework. The following layer diagram illustrates the basic layers and their relationships to one another:

![.NET Micro Framework Layers](images/NetMFLayerDiagram.png)

#### Layers
* [Physical hardware](Hardware Layer) (not shown in diagram)
* [CPU Support layer (CPU)](CPU Layer)
* [Hardware Abstraction Layer (HAL)](HAL Layer)
* [Operating System (OS)](OS Layer)
* [Platform Abstraction Layer (PAL)](PAL Layer)
* [Common Language Runtime (CLR)](CLR Layer)
* [Interop](Interop Layer)
* Base Class Libraries

##### Base Class Libraries (BCL)
These are the standard .NET Assemblies that are part of the framework. These provide the base types like strings and collections along with more advanced support such as networking etc...
