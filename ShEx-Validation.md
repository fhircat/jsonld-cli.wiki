
Example: http://hl7.org/fhir/account-questionnaire.json 

## By ShExJava

```ttl
09:35:25.554 [main] WARN  org.fhircat.jsonld.cli.ToRdf - Error writing file: ../json/account-questionnaire.json: Input file ../json/account-questionnaire.json does not pass ShEx validation.
Invalid shapes: [ValidationResult{node='http://hl7.org/fhir/Questionnaire/qs1', shape='http://hl7.org/fhir/shape/Questionnaire', message='Shape validation failed'}]

```

## By ShExScala

```ttl

09:28:26.156 [main] WARN  org.fhircat.jsonld.cli.ToRdf - Error writing file: ../json/account-questionnaire.json: Input file ../json/account-questionnaire.json does not pass ShEx validation.
Invalid shapes: [ValidationResult{node='http://hl7.org/fhir/Questionnaire/qs1', shape='IRILabel(<http://hl7.org/fhir/shape/Questionnaire>)', message='Error: Node _:3a69701f55ba9228e7efa1f51f23cfd3 has no shape fhir:shape/Questionnaire.item
Errors: Error: Node _:0b5cda9c303b8125d1cf803f11e8db8f has no shape fhir:shape/Questionnaire.item
Errors: Error: Node _:5b42cf2cce58ffef1850fea41f998123 has no shape fhir:shape/Questionnaire.item
Errors: Error matching expression.
 Error: es.weso.rbe.NonNullableError: NonNullable: fhir:Element.extension*,fhir:Element.id?,fhir:BackboneElement.modifierExtension*,fhir:Questionnaire.item.linkId,fhir:Questionnaire.item.definition?,fhir:Questionnaire.item.code*,fhir:Questionnaire.item.prefix?,fhir:Questionnaire.item.text{0,0},fhir:Questionnaire.item.type{0,0},fhir:Questionnaire.item.enableWhen*,fhir:Questionnaire.item.enableBehavior?,fhir:Questionnaire.item.required?,fhir:Questionnaire.item.repeats?,fhir:Questionnaire.item.readOnly?,fhir:Questionnaire.item.maxLength?,fhir:Questionnaire.item.answerValueSet?,fhir:Questionnaire.item.answerOption*,fhir:Questionnaire.item.initial*,fhir:Questionnaire.item.item*,fhir:index{0,0}
Rbe: fhir:Element.id?,fhir:Element.extension*,fhir:BackboneElement.modifierExtension*,fhir:Questionnaire.item.linkId,fhir:Questionnaire.item.definition?,fhir:Questionnaire.item.code*,fhir:Questionnaire.item.prefix?,fhir:Questionnaire.item.text?,fhir:Questionnaire.item.type,fhir:Questionnaire.item.enableWhen*,fhir:Questionnaire.item.enableBehavior?,fhir:Questionnaire.item.required?,fhir:Questionnaire.item.repeats?,fhir:Questionnaire.item.readOnly?,fhir:Questionnaire.item.maxLength?,fhir:Questionnaire.item.answerValueSet?,fhir:Questionnaire.item.answerOption*,fhir:Questionnaire.item.initial*,fhir:Questionnaire.item.item*,fhir:index?
Bag: {| fhir:Element.extension -> 1, fhir:Questionnaire.item.text -> 1, fhir:Questionnaire.item.type -> 1, fhir:index -> 1 |}
Open?: false

 Attempt: Attempt: [_:5b42cf2cce58ffef1850fea41f998123,<http://hl7.org/fhir/shape/Questionnaire.item>]
path:  
 Candidate line:
 Candidate line:
<http://hl7.org/fhir/Element.extension> _:d2960617f57d465c663660df55c38a47 as fhir:Element.extension/@<http://hl7.org/fhir/shape/Extension>
<http://hl7.org/fhir/Questionnaire.item.text> _:69fa05205f44a4ad9f2efc8132f8f4ba as fhir:Questionnaire.item.text/@<http://hl7.org/fhir/shape/string>
<http://hl7.org/fhir/Questionnaire.item.type> _:d1ef1b336939a8d92ac96d074ec1e2f3 as fhir:Questionnaire.item.type/( @<http://hl7.org/fhir/shape/code> AND  { <http://hl7.org/fhir/value> @<http://hl7.org/fhir/ValueSet/item-type>  })
<http://hl7.org/fhir/index> 0 as fhir:index/<http://www.w3.org/2001/XMLSchema#integer> 
  which corresponds to bag:
  {| fhir:Element.extension -> 1, fhir:Questionnaire.item.text -> 1, fhir:Questionnaire.item.type -> 1, fhir:index -> 1 |} 
 does not match expression: 
  fhir:Element.id?,fhir:Element.extension*,fhir:BackboneElement.modifierExtension*,fhir:Questionnaire.item.linkId,fhir:Questionnaire.item.definition?,fhir:Questionnaire.item.code*,fhir:Questionnaire.item.prefix?,fhir:Questionnaire.item.text?,fhir:Questionnaire.item.type,fhir:Questionnaire.item.enableWhen*,fhir:Questionnaire.item.enableBehavior?,fhir:Questionnaire.item.required?,fhir:Questionnaire.item.repeats?,fhir:Questionnaire.item.readOnly?,fhir:Questionnaire.item.maxLength?,fhir:Questionnaire.item.answerValueSet?,fhir:Questionnaire.item.answerOption*,fhir:Questionnaire.item.initial*,fhir:Questionnaire.item.item*,fhir:index?
 Table:Constraints:
fhir:Questionnaire.item.readOnly->@<http://hl7.org/fhir/shape/boolean>
fhir:Questionnaire.item.definition->@<http://hl7.org/fhir/shape/uri>
fhir:Questionnaire.item.maxLength->@<http://hl7.org/fhir/shape/integer>
fhir:index-><http://www.w3.org/2001/XMLSchema#integer>
fhir:Questionnaire.item.prefix->@<http://hl7.org/fhir/shape/string>
fhir:Questionnaire.item.enableBehavior->( @<http://hl7.org/fhir/shape/code> AND  { <http://hl7.org/fhir/value> @<http://hl7.org/fhir/ValueSet/questionnaire-enable-behavior>  })
fhir:Questionnaire.item.linkId->@<http://hl7.org/fhir/shape/string>
fhir:Questionnaire.item.type->( @<http://hl7.org/fhir/shape/code> AND  { <http://hl7.org/fhir/value> @<http://hl7.org/fhir/ValueSet/item-type>  })
fhir:Questionnaire.item.required->@<http://hl7.org/fhir/shape/boolean>
fhir:BackboneElement.modifierExtension->@<http://hl7.org/fhir/shape/Extension>
fhir:Questionnaire.item.answerOption->@<http://hl7.org/fhir/shape/Questionnaire.item.answerOption>
fhir:Questionnaire.item.initial->@<http://hl7.org/fhir/shape/Questionnaire.item.initial>
fhir:Questionnaire.item.enableWhen->@<http://hl7.org/fhir/shape/Questionnaire.item.enableWhen>
fhir:Questionnaire.item.code->@<http://hl7.org/fhir/shape/Coding>
fhir:Questionnaire.item.text->@<http://hl7.org/fhir/shape/string>
fhir:Element.extension->@<http://hl7.org/fhir/shape/Extension>
fhir:Questionnaire.item.answerValueSet->@<http://hl7.org/fhir/shape/canonical>
fhir:Questionnaire.item.item->@<http://hl7.org/fhir/shape/Questionnaire.item>
fhir:Element.id->@<http://hl7.org/fhirpath/System.String>
fhir:Questionnaire.item.repeats->@<http://hl7.org/fhir/shape/boolean>
Paths:
<http://hl7.org/fhir/Questionnaire.item.code>->fhir:Questionnaire.item.code
<http://hl7.org/fhir/Questionnaire.item.answerOption>->fhir:Questionnaire.item.answerOption
<http://hl7.org/fhir/Questionnaire.item.prefix>->fhir:Questionnaire.item.prefix
<http://hl7.org/fhir/Questionnaire.item.type>->fhir:Questionnaire.item.type
<http://hl7.org/fhir/Questionnaire.item.enableBehavior>->fhir:Questionnaire.item.enableBehavior
<http://hl7.org/fhir/Questionnaire.item.linkId>->fhir:Questionnaire.item.linkId
<http://hl7.org/fhir/Questionnaire.item.text>->fhir:Questionnaire.item.text
<http://hl7.org/fhir/Questionnaire.item.answerValueSet>->fhir:Questionnaire.item.answerValueSet
<http://hl7.org/fhir/Questionnaire.item.required>->fhir:Questionnaire.item.required
<http://hl7.org/fhir/Questionnaire.item.maxLength>->fhir:Questionnaire.item.maxLength
<http://hl7.org/fhir/Element.extension>->fhir:Element.extension
<http://hl7.org/fhir/Element.id>->fhir:Element.id
<http://hl7.org/fhir/Questionnaire.item.readOnly>->fhir:Questionnaire.item.readOnly
<http://hl7.org/fhir/Questionnaire.item.item>->fhir:Questionnaire.item.item
<http://hl7.org/fhir/Questionnaire.item.definition>->fhir:Questionnaire.item.definition
<http://hl7.org/fhir/BackboneElement.modifierExtension>->fhir:BackboneElement.modifierExtension
<http://hl7.org/fhir/Questionnaire.item.repeats>->fhir:Questionnaire.item.repeats
<http://hl7.org/fhir/Questionnaire.item.enableWhen>->fhir:Questionnaire.item.enableWhen
<http://hl7.org/fhir/index>->fhir:index
<http://hl7.org/fhir/Questionnaire.item.initial>->fhir:Questionnaire.item.initial
---endTable
 '}]






```