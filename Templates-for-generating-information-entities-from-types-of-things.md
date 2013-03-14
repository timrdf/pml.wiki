```
Class: Name
SubClassOf: pml:Information, prov:value some string

Class: NamedPerson
EquivalentTo: foaf:Person and foaf:firstName some xsd:string and foaf:lastName some xsd:string

Class: PersonNameTemplate
SubClassOf: prov:Activity, prov:used exactly 1 NamedPerson and prov:generated exactly 1 Name

Individual: PersonNameTemplate
Types: pml:Template
Facts: prov:value '''{foaf:firstName} {foaf:lastName}'''
```