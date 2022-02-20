# [Project: Class Diagram](https://github.com/m00racle/Pos-Project/projects/1)
This is the documentation for project progress on UML Class Diagram as seen in the Projects section. 

I need to finish the Class Diagram before coding the whole apps. 
This will make it easier as I will have better guidelines at least on how to build programming structures.

## Getter and Setter Methods in UML
The main question here is on how to declare the getter and setter methods for class properties.
There are many properties in each class thus if I need to define getter and setter one by one it will not be practical.
The question now, is there any alternative ways on declaring getter and/or setter methods for classifier?

According to [this Stack Overflow forum post](https://stackoverflow.com/questions/28139621/shortcut-for-denoting-or-implying-getters-and-setters-in-uml-class-diagrams), I can use shortcut in terms of stereotypes:

![alternative getter/setter in classifier props](./images/getter_setter_uml.png)

The use of << >> is the same as stereotype symbol in the UML 2.0 and above. 
I think the idea here is similar as getter and setter are can be seen as stereotypes but in method realm.

However on another webisite, [researchgate](https://www.researchgate.net/figure/6-Third-diagram-UML-class-model-with-getters-and-setters_fig14_277742083), the example of the class diagram defines each getter and setter one by one as in this image:

![getter and setter defiend for each method](./images/getter_setter_defined.png)

This is less practical when properties are a lot. 
Also note that in terms of inheritance and implementation the classes redo properties declaration in each class while they implement the interface. 
In my opinion this is a bit redundant. However, I can understand if the reason for this redundancy is safety and clarity.