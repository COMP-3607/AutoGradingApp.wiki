Design Patterns:
Facade Pattern
The AutoGrading App contains subsystems of complex moving parts that need to work together cohesively with minimal coupling. To achieve this the AutoGrader.java class was used to implement the Facade pattern. This class brings together all the subsystems by sequencially calling methods from the them to achieve the project's purpose.  

Factory Pattern
The classes that implement the Factory pattern are neatly packaged in TestObjectFactory. The data read from the assignent specification or marking rubric and the submitted Java code are processed by the creator classes in this package producing objects of type CreateClass that will be used later for testing and comparing

Template Pattern


Observer Pattern