# Managing Relations in CAEX

In these programming examples, relations between CAEX objects are created and processed.  


## Working with Class Instance Relations

In AutomationML, the CAEX elements _SystemUnitFamilyType_, _InterfaceFamilyType_, _RoleFamilyType_ and _AttributeFamilyType_ are referred to as classes. It is possible, to instanciate classes; classes and their instances are associated by class-instance relations.

#### 1. **InternalElement** creation by class instantiation.

_InternalElementType_ objects (called **InternalElements**) can be created by instantiation of _SystemUnitFamilyType_ objects.

![](images/RelationsSUC.png)

``` C#
using Aml.Engine.CAEX;

void CreateSystemUnitClassInstance()
{
    var document = CAEXDocument.New_Document ();
    var instanceHierarchy = document.CAEXFile.InstanceHierarchy.Append("iH1");
    var systemUnitClassLib = document.CAEXFile.SystemUnitClassLib.Append("sLib1");
	
    // Adding a new SystemUnitClass to the SystemUnitClassLib.
    var systemUnitClass = systemUnitClassLib.SystemUnitClass.Append("sCl");

    // Insertion of a new class instance (InternalElement) in the InstanceHierarchy
    var internalElement = instanceHierarchy.Insert ( systemUnitClass.CreateClassInstance() );
	
    // The class-instance relation is saved in the InternalElement
    // Assert.AreEqual (internalElement.SystemUnitClass, systemUnitClass)
    // Assert.AreEqual (internalElement.RefBaseSystemUnitPath, systemUnitClass.CAEXPath())
}
```

#### 2. **ExternalInterface** creation by class instantiation.

_ExternalInterfaceType_ objects (called **ExternalInterfaces**) can be created by instantiation of _InterfaceFamilyType_ objects.

![](images/RelationsIC.png)

``` C#
using Aml.Engine.CAEX;

void CreateICClassInstance(InternalElementType internalElement)
{
    var document = internalElement.CAEXDocument;
    var interfaceClassLib = document.CAEXFile.InterfaceClassLib.Append("iLib");
   	
    // Adding a new InterfaceClass to the InterfaceClassLib
    var interfaceClass = interfaceClassLib.InterfaceClass.Append("iClass");

    // insert a new class instance (ExternalInterface) to the internalElement
    var externalInterface = internalElement.Insert ( interfaceClass.CreateClassInstance() );
	
    // The class-instance relation is saved in the ExternalInterface
    // Assert.AreEqual (externalInterface.InterfaceClass, interfaceClass)
    // Assert.AreEqual (externalInterface.RefBaseClassPath, interfaceClass.CAEXPath())
}
```

#### 3. RoleRequirement creation by class instantiation.

_RoleRequirementType_ objects (called **RoleRequirements**) can be created by instantiation of _RoleFamilyType_ objects.

![](images/RelationsRC.png)

#### 4. AttributeType creation by class instantiation.

_AttributeType_ objects (called **Attributes**) can be created by instantiation of _AttributeFamilyType_ objects.

![](images/ATRelation.png)



[Back To Top](#Managing-Relations-in-CAEX)

## Working with Instance to Instance Relations

#### 1. Creation of instance to instance relations with **InternalLinks**.

_InternalLinkType_ objects (called **InternalLinks**) relate two InternalElements. The linkage uses ExternalInterfaces, attached to the InternalElements.

``` C#
using Aml.Engine.CAEX;

var document = CAEXDocument.New_Document ();
var instanceHierarchy = document.CAEXFile.InstanceHierarchy.Append("instanceHierarchy");
var interfaceClassLib = document.CAEXFile.InterfaceClassLib.Append("interfaceClassLib");
var interfaceClass = interfaceClassLib.InterfaceClass.Append("interfaceClass");

// create an InternalElement which is a common parent to hold the InternalLink
var linkParent = instanceHierarchy.InternalElement.Append ("linkParent");

// create the instances
var internalElementA = linkParent.InternalElement.Append ("internalElementA");
var internalElementB = linkParent.InternalElement.Append ("internalElementB");

// create the Interfaces for the InternalLink connection
internalElementA.ExternalInterface.Append ("a");
internalElementB.ExternalInterface.Append ("b");

// create the instance to instance relation
var relation = InternalLinkType.New_InternalLink (internalElementA.ExternalInterface["a"], internalElementB.ExternalInterface["b"], "rel1");

// an alternative way is, to use the InternalLink collection
// var relation = linkParent.InternalLink.Append ("rel1");
// relation.AInterface = internalElementA.ExternalInterface["a"];
// relation.BInterface = internalElementB.ExternalInterface["b"];
```
#### 8. Creation of class to class relations using AutomationML Base Classes

Class to class relations define inheritance relationships between a base class and its derived subclass. 
Relationships are only defined between classes of the same type, which are _RoleFamilyType_, _SystemUnitFamilyType_, _InterfaceFamilyType_ and _AttributeFamilyType_.

#### See Also

- [IClassWithBaseClassReference](Aml.Engine.CAEX/IClassWithBaseClassReference/README.md/)
- [BaseClass](Aml.Engine.CAEX/InterfaceFamilyType/BaseClass.md/), 
- [InterfaceClassLib](Aml.Engine.AmlObjects/AutomationMLInterfaceClassLibType/README.md/) 
- [MakeAutomationMLBaseInterface](Aml.Engine.AmlObjects/AutomationMLInterfaceClassLib/MakeAutomationMLBaseInterface.md/)

``` C#
using Aml.Engine.CAEX;
using Aml.Engine.AmlObjects;

var document = CAEXDocument.New_Document ();

// the first solution shows an implementation, which uses existing libraries and classes
void methodWithClasses ()
{
    // add the AutomationMLInterfaceClassLib
    var amlBaseICLib = AutomationMLInterfaceClassLibType.InterfaceClassLib(document);
    var interfaceClassLib = document.CAEXFile.InterfaceClassLib.Append("interfaceClassLib");

    var interfaceClass = interfaceClassLib.InterfaceClass.Append("interfaceClassClass");
    var interfaceClass.BaseClass = amlBaseICLib.AutomationMLClass(AutomationMLInterfaceClassLib.AutomationMLBaseInterface);
}

// the second solution shows an implementation, which uses the standardized class path
void methodWithClassPath ()
{
    var interfaceClassLib = document.CAEXFile.InterfaceClassLib.Append("interfaceClassLib");
    var interfaceClass = interfaceClassLib.InterfaceClass.Append("interfaceClassClass");
    
    // creates a class relation to the AutomationML Base Interface Class
    interfaceClass.MakeAutomationMLBaseInterface();
}
```
