# Basic code examples

This topic contains the following examples:
<ul>
<li><a href="#Loading-a-Document">Loading a Document</a></li>
<li><a href="#Saving-a-Document">Saving a Document</a></li>    
<li><a href="#Creation-of-a-CAEX-document-with-Internal-Elements">Creation of a CAEX document</a></li>
<li><a href="#Accessing-properties-using-Indexers">Accessing properties using Indexers</a></li>
<li><a href="#Traversing-an-Instance-Hierarchy">Traversing an Instance Hierarchy</a></li>
<li><a href="#Copying-Elements">Copying Elements</a></li>
<li><a href="#Insertion-of-Elements">Insertion of Elements</a></li>
<li><a href="#Removal-of-Elements">Removal of Elements</a></li>
</ul>

These code examples show basic principles for AutomationML application development using the **AMLEngine**. 
The class diagram below  only shows the top level classes used in the examples and which are needed to model an automation system topology. The CAEX Classes are all defined in the [Aml.Engine.CAEX](https://github.com/AutomationML/AMLEngine2.1/blob/master/Documentation/Aml.Engine.CAEX/README.md) namespace. 

![](images/CLMain.png)

The [CAEXDocument](https://github.com/AutomationML/AMLEngine2.1/blob/master/Documentation/Aml.Engine.CAEX/CAEXDocument/README.md) represents the base class for creating and processing AutomationML documents. There are various loading methods for processing existing documents. The most common is loading a document from a file. Other loading methods exist for byte arrays, streams or strings.
Loading a document from a stream is required for processing packed documents of an [AutomationML container](https://github.com/AutomationML/AMLEngine2.1/blob/master/Documentation/Aml.Engine.AmlObjects/AutomationMLContainer/README.md).

#### 1. Loading a Document

``` C#
using Aml.Engine.CAEX;
using Aml.Engine.AmlObjects;

// loading from a file
var document = CAEXDocument.LoadFromFile ("myFile.aml");

// loading an AutomationML container from a file and the contained root
// AutomaitonML document from the container stream.
var container = new AutomationMLContainer ("myContainer.amlx");
var rootDocument = CAEXDocument.LoadFromStream ( container.RootDocumentStream());
```

[Back to the Top](#Basic-code-examples)

#### 2. Saving a Document

CAEX documents can be saved as a file, a stream or a string.


``` C#
using Aml.Engine.CAEX;

CAEXDocument.SaveToFile ("myFile.aml", true);
```

[Back to the Top](#Basic-code-examples)

#### 3. Creation of a CAEX document with Internal Elements

With the introduction of CAEX version 3.0, CAEX documents can be created in different versions. The standard, without explicit version specification, is the use of CAEX 3.0.

``` C#
using Aml.Engine.CAEX;

// a version CAEX 3.0 document
var document = CAEXDocument.New_Document ();

// appending some content
var myIH = document.CAEXFile.InstanceHierarchy.Append("myIH");
var myIE = myIH.InternalElement.Append("myIE");

// a version 2.15 document
var document2 = CAEXDocument.New_Document (CAEXSchema.CAEX2_15);

```

[Back to the Top](#Basic-code-examples)

#### 4. Accessing properties using Indexers

There are index based access methods to get a specific element in a sequence. In most sequences in CAEX, name uniqueness is required. The element name can therefore be used as an index. Another index used is a name-value pair, the name denotes a property of an element and the value denotes the property value.

``` C#
using Aml.Engine.CAEX;

var document = CAEXDocument.New_Document ();
var myIH = document.CAEXFile.InstanceHierarchy.Append("myIH");
myIH.Version = "1.0";

// Get the first CAEXElement from the sequence of elements
myIH = document.CAEXFile.InstanceHierarchy[0];

// Get the first CAEXElement from the sequence of elements with the name "myIH"
myIH = document.CAEXFile.InstanceHierarchy["myIH"];

// Get the first CAEXElement with a specific attribute AND value from the sequence of elements
myIH = document.CAEXFile.InstanceHierarchy[(Name:"Version", Value:"1.0")];
```

[Back to the Top](#Basic-code-examples)

#### 5. Traversing an Instance Hierarchy

The most common way to process elements is to search the element hierarchy. The direct children of an element can be searched or all descendants of an element or all descendants with certain properties.

``` C#
using Aml.Engine.CAEX;
var document = CAEXDocument.LoadFromFile("myFile.aml");

// browse the Instance Hierarchies in the file to import some elements
foreach (var instanceHierary in document.CaexFile.InstanceHierarchy)
{
    // browse all InternalElements deep and import the internal Elements to your system
    foreach (var internalElement in instanceHierarchy.Descendants<InternalElementType>())
    {
        // ToDo: add code to import the InternalElement
    }
}
```

[Back to the Top](#Basic-code-examples)

#### 6. Copying Elements

When CAEX Elements are copied you can decide to automatically assign new IDs to the copied elements. If the copied structure contains ID references, then these references will also get updated. When classes are copied, it is possible to copy the class either with or without all its contained child classes. 

``` C#
using Aml.Engine.CAEX;

void CopyElements(CAEXDocument document)
{
    // adding a Class library and some classes organized in a class tree 
    var systemUnitClassLib = document.CAEXFile.SystemUnitClassLib.Append("Slib");
    var suc1 = systemUnitClassLib.SystemUnitClass.Append("s1");
    var suc2 = suc1.SystemUnitClass.Append("s2");
    var suc3 = suc2.SystemUnitClass.Append("s3");

    // adding some elements to the class
    suc1.InternalElement.Append("ie1");

    // copies the full class tree including the elements
    var suc1Tree = suc1.Copy(deepCopy:true, assignNewIDs:true, includeSubClasses:true);

    // copies only suc1, omitting the nested classes
    var suc1Class = suc1.Copy(deepCopy:true, assignNewIDs:true, includeSubClasses:false);

    // copies only suc1, omitting the nested classes and elements
    var suc1ClassWithoutElements = suc1.Copy(deepCopy:false, assignNewIDs:true, includeSubClasses:false);
}        

```

[Back to the Top](#Basic-code-examples)

#### 7. Insertion of Elements

The CAEX Class model defines various element sequences where you can insert new elements. You need not to know the appropriate sequence for an element, the **AMLEngine** always selects the correct sequence on insertion requests. 

``` C#
using Aml.Engine.CAEX;

void InsertElements(CAEXDocument document)
{
    // adding a Class library and a class with element and attribute
    var systemUnitClassLib = document.CAEXFile.SystemUnitClassLib.Append("Slib");
    var suc1 = systemUnitClassLib.SystemUnitClass.Append("s1");
    var element = suc1.InternalElement.Append("element1");
    var attribute = suc1.Attribute.Append("attribute1");

    // insert an element copy to the class; the element is automatically
    // inserted as the last element in the InternalElement collection of the class.
    suc1.Insert(element.Copy(), asFirst: false);

    // inserts a copy of the element after the element.
    element.InsertAfter((InternalElementType)element.Copy());

    // inserts a copy of the element at position 1 of the InternalElement collection
    // (it becomes the 2nd. element in the collection)
    suc1.InternalElement.InsertAt(1, (InternalElementType)element.Copy());

    // inserts an attribute copy at the first position; the element is automatically
    // inserted in the Attribute collection of the class.
    suc1.Insert(attribute.Copy(), asFirst: true);
}      

```

[Back to the Top](#Basic-code-examples)

#### 8. Removal of Elements

When elements are removed from a document it is possible for specific elements to also remove all remaining references to the element. 

``` C#
using Aml.Engine.CAEX;

void RemoveElements(CAEXDocument document)
{
    // adding a Class library and some classes organized in a class tree 
    var systemUnitClassLib = document.CAEXFile.SystemUnitClassLib.Append("Slib");
    var suc1 = systemUnitClassLib.SystemUnitClass.Append("s1");
    var suc2 = suc1.SystemUnitClass.Append("s2");
    var suc3 = suc2.SystemUnitClass.Append("s3");
    var suc4 = suc2.SystemUnitClass.Append("s3");

    // suc2 becomes a sub class from suc1
    suc2.BaseClass = suc1;

    // suc3 becomes a sub class from suc2
    suc3.BaseClass = suc2;

    // suc4 becomes a sub class from suc3
    suc4.BaseClass = suc3;

    // this will remove the class suc2 and the base class relation in suc3
    suc2.Remove(removeRelations:true);

    // this will remove the class suc3 but not the base class relation in suc4
    suc3.Remove(removeRelations:false);
}
 
```


[Back to the Top](#Basic-code-examples)
