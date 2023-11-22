Design Patterns:
Facade Pattern
The AutoGrading App contains subsystems of complex moving parts that need to work together cohesively with minimal coupling. To achieve this the AutoGrader.java class was used to implement the Facade pattern. This class brings together all the subsystems by sequencially calling methods from the them to achieve the project's purpose.  

Factory Pattern
The classes that implement the Factory pattern are neatly packaged in TestObjectFactory. The data read from the assignent specification or marking rubric and the submitted Java code are processed by the creator classes in this package producing objects of type CreateClass that will be used later for testing and comparing during evaluation.

Template Pattern
The classes that implement the Template pattern are neatly packaged in TestTemplate. The purpose of this package is to evaluate the data structures of objects from the Factory pattern and their results. Test.java is an interface that contains methods specifying the skeleton of algorithms whose method bodies will be determined by the subclasses that implements the interface.

Observer Pattern
The classes that implement the Observer pattern are located in TestObjectFactory. This pattern was used to moniteor the changing pass or fail states of objects that are being tested which will then notify the appropriate classes responsible for storing the results of a student submission which will be printed to the user in PDF format.

SOLID Principles:
All SOLID principles were adhered to in the making of this app. The more prevalent application of the principles were the Open/Close principle for aspects like file reading and some design patterns, Single Responsibility that was applied to classes like App, AutoGrader or SchemeCreator classes which were dedicated to one task.

https://github.com/COMP-3607/AutoGradingApp/blob/main/autograding/src/main/java/autograding/TestObjectFactory/TextAnalyzer.java
The TextAnalyzer class seen in the above link is an abstract class that declares the essential methods for the creator classess to inherit and override if needed. This class is essential to the factory pattern because its subclasses will define the factory method createTestObject which will return an object that implements the CreateClass interface.

https://github.com/COMP-3607/AutoGradingApp/blob/main/autograding/src/test/java/autograding/SubmissionClassCreatorTest.java
The Test class from the above link was implemented using JUnit5 API for testing the methods used to create objects for evaluationg, these methods are vital to the desired object created from the Factory pattern

URL to class diagram:
https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=AutoGrader_ClassDiagram#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1vbMKbumFlZOkii4LTfrtlo5xemoxpMpb%26export%3Ddownload

![AutoGrader_ClassDiagram](https://github.com/COMP-3607/AutoGradingApp/assets/77939053/80b270da-727a-4997-8687-40c5aa6eb62c)
