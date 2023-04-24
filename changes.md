# CAEX Changes


Differences between CAEX 2.15 and CAEX 3.0.   
Edited by Prof. Dr.-Ing. Rainer Drath, Hochschule Pforzheim


This topic contains the following sections:

<ul>
<li><a href="#mandatory-attribute-refbaseroleclasspath">Mandatory Attribute RefBaseRoleClassPath</a></li>
<li><a href="#native-support-of-multiple-role-references">Native Support of multiple role references</a></li>
<li><a href="#attributelibrary-and-attributefamiliytype-with-reference">AttributeLibrary and AttributeFamiliyType with reference</a></li>
<li><a href="#xs-anytype-removed-and-replaced">xs:anyType removed and replaced</a></li>
<li><a href="#native-support-of-nested-interfaces">Native support of nested interfaces</a></li>
<li><a href="#superiorstandardversion">SuperiorStandardVersion</a></li>
<li><a href="#sourcedocumentinformation">SourceDocumentInformation</a></li>
<li><a href="#sourceobjectinformation">SourceObjectInformation</a></li>
<li><a href="#namespace-definition">Namespace definition</a></li>
<li><a href="#mirror-objects">Mirror objects</a></li>
<li><a href="#internallink">InternalLink</a></li>
<li><a href="#interface-mappings">Interface Mappings</a></li>
</ul>

AmlEngine2.1 supports AutomationML documents based on CAEX 2.15 as well as documents, based on CAEX 3.0.
The main differences between these versions are listed below. 
A document transformation service can be used, to transform CAEX 2.15 documents to CAEX 3.0 documents and back. 
An example implementation is provided [here](../Samples/service.md).


## Mandatory Attribute `RefBaseRoleClassPath`

The Attribute [`RefBaseRoleClassPath`](https://automationml.github.io/AMLEngine2.1/html/P_Aml_Engine_CAEX_RoleRequirementsType_RefBaseRoleClassPath.htm) defined for a [`RoleRequirementsType`](https://automationml.github.io/AMLEngine2.1/html/Properties_T_Aml_Engine_CAEX_RoleRequirementsType.htm) is mandatory in CAEX 3.0
\
![](media/c1.png)
\
[Back To Top](#CAEX-Changes)

## Native Support of multiple role references

In CAEX 3.0, the CAEX Element [`InternalElementType`](https://automationml.github.io/AMLEngine2.1/html/T_Aml_Engine_CAEX_InternalElementType.htm) can have multiple [`RoleRequirements`](https://automationml.github.io/AMLEngine2.1/html/P_Aml_Engine_CAEX_InternalElementType_RoleRequirements.htm) assigned.

The [`MappingObject`](https://automationml.github.io/AMLEngine2.1/html/P_Aml_Engine_CAEX_RoleRequirementsType_MappingObject.htm) is moved below the `RoleRequirements` to define their context.
\
![](media/c2.png) 
\
[Back To Top](#CAEX-Changes)


## `AttributeLibrary` and `AttributeFamiliyType` with reference

The [`AttributeTypeLib`](https://automationml.github.io/AMLEngine2.1/html/T_Aml_Engine_CAEX_AttributeTypeLibType.htm) is a new library type in CAEX 3.0. It contains [`AttributeFamilyTypes`](https://automationml.github.io/AMLEngine2.1/html/T_Aml_Engine_CAEX_AttributeFamilyType.htm) which can be referenced in Attributes with the [`RefAttributeType`](https://automationml.github.io/AMLEngine2.1/html/P_Aml_Engine_CAEX_AttributeTypeType_RefAttributeType.htm) to define the Attribute Type.
\
![](media/c3.png)
\

**Attribute Library Example**
\
![](media/c4.png)
\
[Back To Top](#CAEX-Changes)


## `xs-anyType` removed and replaced

The `xs:anyType` has been replaced with `xs:string` as value type.
\
![](media/c5.png)
\
[Back To Top](#CAEX-Changes)

## Native support of nested interfaces

The `InterfaceClassType` can contain child [`ExternalInterfaceType`](https://automationml.github.io/AMLEngine2.1/html/P_Aml_Engine_CAEX_InterfaceClassType_ExternalInterface.htm) elements.
\
![](media/c6.png)
\
[Back To Top](#CAEX-Changes)


## `SuperiorStandardVersion`

The new attribute [`SuperiorStandardVersion`](https://automationml.github.io/AMLEngine2.1/html/P_Aml_Engine_CAEX_CAEXFileType_SuperiorStandardVersion.htm) allows defining the superior version number of the used AutomationML standard.
\
![](media/c7.png)
\
[Back To Top](#CAEX-Changes)



## `SourceDocumentInformation`

In CAEX 3.0, the [`SourceDocumentInformation`](https://automationml.github.io/AMLEngine2.1/html/P_Aml_Engine_CAEX_CAEXFileType_SourceDocumentInformation.htm) shall be used to define information about the data source.
\
![](media/c8.png)
\
[Back To Top](#CAEX-Changes)



## `SourceObjectInformation`

The new element [`SourceObjectInformation`](https://automationml.github.io/AMLEngine2.1/html/P_Aml_Engine_CAEX_CAEXBasicObject_SourceObjectInformation.htm) can be used to store the original object-ID of the belonging document source and object source.
\
![](media/c9.png)
\
[Back To Top](#CAEX-Changes)



## Namespace definition

In CAEX 3.0 a namespace definition for the CAEX schema is added.
\
![](media/c10.png)
\
[Back To Top](#CAEX-Changes)



## Mirror objects

In CAEX 3.0 the Mirror concept is extended to [attributes](https://automationml.github.io/AMLEngine2.1/html/P_Aml_Engine_CAEX_AttributeType_Master.htm) and [external interfaces](https://automationml.github.io/AMLEngine2.1/html/P_Aml_Engine_CAEX_ExternalInterfaceType_Master.htm) but forbids that mirror objects hold individual children or attributes.

\
![](media/c11.png)
\
[Back To Top](#CAEX-Changes)



## `InternalLink`

The modeling of `InternalLinks` has been refined. The [`RefPartnerSideA`](https://automationml.github.io/AMLEngine2.1/html/P_Aml_Engine_CAEX_InternalLinkType_RefPartnerSideA.htm) and [`RefPartnerSideB`](https://automationml.github.io/AMLEngine2.1/html/P_Aml_Engine_CAEX_InternalLinkType_RefPartnerSideB.htm) are mandatory, open links are reflected by an empty string.

\
![](media/c12.png)
\
[Back To Top](#CAEX-Changes)



## Interface Mappings

The [`InterfaceNameMapping`](https://automationml.github.io/AMLEngine2.1/html/T_Aml_Engine_CAEX_InterfaceNameMappingType.htm) has been replaced by the [`InterfaceIdMapping`](https://automationml.github.io/AMLEngine2.1/html/T_Aml_Engine_CAEX_InterfaceIDMappingType.htm). Interface mapping bases on the `CAEXObject` IDs instead of the `CAEXObject` names.

\
![](media/c13.png)
\
[Back To Top](#CAEX-Changes)
