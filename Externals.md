# Working with external referenced documents

This topic contains the following examples:
<ul>
<li><a href="#Outsourcing-a-document-library">Outsourcing a document library</a></li>
<li><a href="#Access-an-external-class">Access an external class</a></li>
<li><a href="#Create-a-derived-class-from-an-external-class">Create a derived class from an external class</a></li>
</ul>

These code examples show how to work with external referenced documents using the **Aml.Engine** and the service extension **Aml.Engine.Services**.  

The [`SplitService`](https://automationml.github.io/AMLEngine2.1/html/T_Aml_Engine_Services_SplitService.htm) is used in the examples to outsource libraries into external documents. The [`ExternalReferenceResolver` service](https://automationml.github.io/AMLEngine2.1/html/T_Aml_Engine_Services_ExternalReferenceResolver.htm) is used to resolve references which address CAEX-objects in outsourced external documents. The `ExternalReferenceResolver` can load documents if the path, defined in the `ExternalReference` element is accessible. Local files as well as web resources can be loaded.

### Outsourcing a document library

In this example the standard AutomationML `RoleClassLibrary` is outsourced into an external document using the `SplitService`. A `RoleClass`, contained in the outsourced library, is assigned to a `SystemUnitClass`.

``` C#
using Aml.Engine.AmlObjects;
using Aml.Engine.CAEX;
using Aml.Engine.CAEX.Extensions;
using Aml.Engine.Services;
using Aml.Engine.Services.Interfaces;

public CAEXDocument OutsourceLibrary()
{
    // creates an empty CAEX document
    var document = CAEXDocument.New_CAEXDocument();
   
    // registration of the split service
    var splitService = SplitService.Register();
	
    // Add the AutomationMLBaseRoleClassLib to the document and mark the library as a split point
    splitService.SetSplitPoint(document.AddAutomationMLBaseRoleClassLib());

    // Append a SystemUnitClass referencing the standard Resource-RoleClass
    var s1 = document.SytemUnitClassLib.Append("slib").SystemUnitClass.Append("s1");
    s1.AddRoleClassReference(AutomationMLBaseRoleClassLib.Resource);

    // Outsource the AutomationMLBaseRoleClassLib to an external file
    splitService.Split(document, alias:"Base", filePath:"./base.aml");
	
    // Remove the SplitService from the Service Registration
    SplitService.UnRegister();
	
    // When the split is executed, the document contains a new external reference with
    // the provided 'alias' and 'path'. The RoleClassLibrary is removed from the document. 
    // The reference to the roleClass is changed to a reference with the defined alias.
    // This is checked with the following assertions.
    // -----------------------------------------------------------------------------------
    // Assert.NotNull(document.ExternalReferenceFromAlias("Base"));
    // Assert.IsNull (document.RoleClassLib[0]);
    // Assert.AreEqual ("Base@AutomationMLBaseRoleClassLib/AutomationMLBaseRole/Resource", 
    // 		s1.SupportedRoleClass[0].RefRoleClassPath);
    // -----------------------------------------------------------------------------------

    return document;
}
```

[Back to the Top](#Working-with-external-referenced-documents)

### Access an external class

In this example an external class contained in the previously outsourced library is accessed. To access the class, the `ExternalReferenceResolver` service is needed. 

``` C#
using Aml.Engine.AmlObjects;
using Aml.Engine.CAEX;
using Aml.Engine.CAEX.Extensions;
using Aml.Engine.Services;
using Aml.Engine.Services.Interfaces;

public void AccessExternalRoleClass()
{
    // use the CAEX document from the previous example
    var document = OutsourceLibrary();   

    // To work with external classes, the ExternalReferenceResolver is needed
    var externalsResolver = ExternalReferenceResolver.Register();

    // Get the systemUnitClass
    var s1 = document.SytemUnitClassLib["slib"]["s1"];
	
    // Get the supported roleClass, this roleClass is found by the ExternalReferenceResolver in the
    // outsourced library.
    var roleClass = s1.Roles.First();
	
    // The following assertions hold
    // ----------------------------------------------------------------------------
    // Assert.IsNotNull(roleClass);
    // Assert.AreNotEqual(roleClass.Document, s1.Document);	
    // Assert.IsTrue (externalsResolver.IsExternal(roleClass.Node, out var alias));            
    // ----------------------------------------------------------------------------
    
    // add a child systemUnitClass
    var s1_1=(SystemUnitFamilyType) s1.AddChild("s1_1");

    // assign the external roleClass to the systemUnitClass
    s1_1.AddRoleClassReference(roleClass);

    // The roleClass is recognized as an external Object and the reference to the class
    // is created including the alias of the external document    
    // ----------------------------------------------------------------------------------
    // Assert.AreEqual("Base@AutomationMLBaseRoleClassLib/AutomationMLBaseRole/Resource", 
    // 		s1_1.SupportedRoleClass[0].RefRoleClassPath);    
    // ----------------------------------------------------------------------------------
	
    // Add a new RoleClass Library with a new role derived from the external role
    var myResource = document.RoleClassLib.Append("rLib").RoleClass.AppendWithReference(
		"myResource", referencedClass:roleClass, out var isReferenced);
     
    // The assertions check, wether the reference is created and defined with an alias
    // ----------------------------------------------------------------------------------
    // Assert.AreEqual("Base@AutomationMLBaseRoleClassLib/AutomationMLBaseRole/Resource", 
    // 		myResource.RefBaseClassPath);
    // Assert.IsTrue(isReferenced);
    // ----------------------------------------------------------------------------------
}
```

[Back to the Top](#Working-with-external-referenced-documents)

### Create a derived class from an external class

In this example a new `RoleClass` is created with a relation to an external base class contained in the previously outsourced library. To access the class, the `ExternalReferenceResolver` service is needed. 

``` C#
using Aml.Engine.AmlObjects;
using Aml.Engine.CAEX;
using Aml.Engine.CAEX.Extensions;
using Aml.Engine.Services;
using Aml.Engine.Services.Interfaces;

public void DeriveFromExternalRoleClass()
{
    // use the CAEX document from the first example
    var document = OutsourceLibrary();   

    // To work with external classes, the ExternalReferenceResolver is needed
    var externalsResolver = ExternalReferenceResolver.Register();	
	
    // Find the baseRole Class in the external document.
    // Variant 1: Use the alias path and search from the document. 
    // The alias path is formatted using string interpolation and defined constants 
    var path = $"Base{CAEXPathBuilder.AliasSeparator}{AutomationMLBaseRoleClassLib.Resource}";
    var roleClass = document.FindByPath (path) as RoleFamilyType;
	
    // Variant 2: Locate the external document and use the standard path
    var result = externalsResolver.LoadOrGetReferencedDocument(document.ExternalReferenceFromAlias("Base"));
    if (result.Document == null)
    {
	Console.WriteLine(result.Message);
    }
    else
    {
	// the result.Document ist the document, containing the external library
	roleClass = result.Document.FindByPath(AutomationMLBaseRoleClassLib.Resource) as RoleFamilyType;
    }
	
    // To get the external reference by an alias an indexed access is also possible
    // var extRef = document.CAEXFile.ExternalReference[(CAEX_CLASSModel_TagNames.ALIAS_ATTRIBUTE, "Base")];
	
    // Add a new RoleClassLibrary with a new RoleClass, derived from the external RoleClass
    // The RoleClass "myRessource" gets a reference to the external Resource-RoleClass
    var myResource = document.RoleClassLib.Append("rLib").RoleClass.AppendWithReference(
		name:"myResource", referencedClass:roleClass, out var isReferenced);
     
    // The assertions check, wether the reference is created and defined with an alias
    // ----------------------------------------------------------------------------------
    // Assert.AreEqual("Base@AutomationMLBaseRoleClassLib/AutomationMLBaseRole/Resource", 
    // 		myResource.RefBaseClassPath);
    // Assert.IsTrue(isReferenced);
    // ----------------------------------------------------------------------------------
}
```

[Back to the Top](#Working-with-external-referenced-documents)

