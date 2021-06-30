# Scope

Establish guidelines how to represent numerical codes and identifiers:
* either integer-based with restrictions on minimal/maximal value
* as string-based types with regexp
  * either fixed-width mandating any leading zeros
  * either regexp forbidding leading zeros

Related issue: https://github.com/belgif/rest-guide/issues/60

# Examples

a) EmployerId and EnterpriseNumber (similar for EstablishmentUnitNumber and CbeNumber)

As string:
```
  EmployerId:
    description: Definitive or provisional NSSO number, assigned to each registered employer or local or provincial administration.
    type: string
    pattern: '^5?\d{9}$' # first digit 5 indicates a provisional NSSO number
    example: '000100006'

  EnterpriseNumber:
    description: Identifier issued by CBE for a registered organization
    type: string
    pattern: '^[0|1]\d{9}$'
```

As integer:
```
  EmployerId:
    description: Definitive or provisional NSSO number, assigned to each registered employer or local or provincial administration.
    type: integer
    minimum: 0
    maximum: 5999999999
    example: 197
   #this allows some invalid values like 10 digits starting with 4

  EnterpriseNumber:
    description: Identifier issued by CBE for a registered organization
    type: integer
    minimum: 100000000
    maximum: 1999999999
    example: 880813349
```

c) For Ssin, it is agreed to use string representation, because its fixed length and leading zeros have a meaning (year of birth).

```YAML
    Ssin:
      description: Social Security Identification Number issued by the National Register or CBSS
      type: string
      pattern: '^\d{11}$'
```

d) GenderCode

```YAML
    GenderCode:
      description: 'Gender of a person, following the ISO 5218 standard: 0 = Unknown, 1 = male, 2 = female'
      type: integer
      enum:
        - 0
        - 1
        - 2
```

e) Other

Current definitions:

* MunicipalityCode: numerical 5 digits 10000-99999
  * https://statbel.fgov.be/nl/over-statbel/methodologie/classificaties/geografie
  * + special codes for regions, arrondissements, provinces, kingdom
* part of municipalities (less used): num5 + letter A-Z
* CountryNisCode: numerical 3 digits 100-999
* EmployerId (beta): string with pattern '^5?\d{9}$'  - optional first digit 5 indicates a provisional NSSO number
* NR codes: https://www.ksz-bcss.fgov.be/sites/default/files/assets/diensten_en_support/tss_registries_concepts_nl.docx (chapter 11)
  * nobility title list: 1-26   xsd: 1-2 position string
  * civil state xsd: integer, 0-99  
  * type of birth certificate   xsd: integer, 0-99  
  * subregister 0-99 int
  * position in family 0-99 int
  * cohousing 0-99 int
  * postCode (text in PersonService - international type string 1-15 length) 
  * absence code: 0-99 int
* dmfa https://www.socialsecurity.be/lambda/portail/glossaires/dmfa.nsf/web/glossary_home_nl
  * employerClass 0-999 int
  * workerCode 0-999
  * attestationId 0-99999999999 (up to 11 digits)
  * oriolusValidationCode 0/1
  * trusteeShipType 0/1
  * serviceCodeType 0-999
  * sectorDetailType 0-999
  * ...

# Current guideline

When defining the type for a property representing a numerical code or identifier:

if the values constitute a list of sequentially generated codes (e.g. gender ISO code), type: integer SHOULD be used. It is RECOMMENDED to further restrict the format of the type (e.g. format: int32).

if the values are of fixed length or not sequentially generated, type: string SHOULD be used (e.g. Ssin, EnterpriseNumber). This avoids leading zeros to be hidden.

When using a string data type, each code SHOULD have a unique representation, e.g. don’t allow representations both with and without a leading zeros or spaces for a single code. If possible, specify a pattern with a regular expression restricting the allowed representations.

# Prior art

_Zalando_

https://opensource.zalando.com/restful-api-guidelines/#228
 MUST use URL-friendly resource identifiers: [a-zA-Z0-9:._\-/]* [228]

https://opensource.zalando.com/restful-api-guidelines/#144
SHOULD only use UUIDs if necessary [144]

* lists usability disadvantages of UUIDs
* UUIDs should be avoided when not needed for large scale id generation. Instead, for instance, server side support with id generation can be preferred
* Please be aware that sequential, strictly monotonically increasing numeric identifiers may reveal critical, confidential business information, like order volume, to non-privileged clients.
* In any case, we should always use string rather than number type for identifiers. This gives us more flexibility to evolve the identifier naming scheme. Accordingly, if used as identifiers, UUIDs should not be qualified using a format property.

_PayPal_

https://github.com/paypal/api-standards/blob/master/api-style-guide.md#resource-identifiers

APIs MUST NOT use the database sequence number as the resource identifier.
A UUID, Hashed Id (HMAC based) is preferred as a resource identifier.
Resource IDs SHOULD try to use either Resource Identifier Characters or ASCII characters. There SHOULD NOT be any ID using UTF-8 characters.
Enumeration values can be used as sub-resource IDs. String representation of the enumeration value SHOULD be used.

_Austrialian Government_ 

https://api.gov.au/standards/national_api_standards/definitions.html#resource-identifier

As long as the identifier is unique within your application it can be any string of characters or numbers.

_Google_ 

https://cloud.google.com/apis/design/resource_names#resource_id

API services should use URL-friendly resource IDs when feasible. 

_Vlaanderen_

Een resource identifier dient één enkele (desnoods applicatie geconcateneerde) unieke key te zijn waarmee één resource zal terug te vinden zijn.

De unieke key moet voldoen aan semantische coherentie. Dat wil zeggen dat het niet toegelaten is dat dezelfde unieke key zal gebruikt worden om doorheen de tijd naar verschillende objecten te verwijzen. De toestand van dat object waarnaar het verwijst kan wel wijzigen.
Gebruik geen URI als resource identifier. Bij voorkeur worden GUID's of long integers aangeraden. Bestaande businessdomein identificatoren zoals ISBN-nummers, CAPA key, rijksregisternummers, ... vormen ook een goede keuze.

Motivatie: URI's als resource identifier zijn lang én vereisen het toepassen van URL encoding, wat de leesbaarheid en het gebruik van de API bemoeilijkt.

[ ... ]

Indien men identificatoren wenst te ontsluiten op het web, dan verwijzen we naar de URI standaard voor persistente identificatoren.

_Heroku_ 

https://geemus.gitbooks.io/http-api-design/content/en/responses/provide-resource-uuids.html

Give each resource an id attribute by default. Use UUIDs unless you have a very good reason not to. Don’t use IDs that won’t be globally unique across instances of the service or other resources in the service, especially auto-incrementing IDs.

# Options

A) 
if the codes and identifiers are always represented as fixed length => string with regexp
otherwise: integer

TODO: quid identifiers/codes that don't allow 0 is first digit like CountryNisCode (100-999)?

B)
all codes and identifiers should be encoded as string
String representation shouldn't be ambiguous (leading zeros, spaces)
=> regexp to enforce it

# Requirements

**1. Avoid non-intentional usage of identifiers**

Operations like +, -, *, /, mod are not defined for identifiers. So we should not treat them as numericals.
If identifiers have some internal structure like containing a checksum, then this can be expressed somehow. That is then an operator for that kind of identifiers.

By treating it as an identifier we also ensure data interoperability because applications are not using it in an non-intentional usage. Like e.g. deriving from the identifier the age of person. From a data-perspective that is dangerous.

**2. Conversion of non-significant leading zeros**

If string with leading zeros mandatory and regexp:
* user input may need to be pre-processed with zero-left-padding before sending to API

**3. Conversion errors**

Errors may occur when converting integer from/to string (e.g. with or without leading zero):
* "880813349" != "0880813349" (string comparison) => NOK
* 880813349 == 0880813349 (number comparison) => OK

For OpenAPI-aware programs, this shouldn't be a problem (i.e. code generated from the OpenAPI file).
Otherwise:
* in JSON payload, the number or string type is explicit (unlike XML), lowering chance on conversion errors:
  * "employerId": "0123456789" = string
  * "employerId": 0123456789  = integer
* for params in URLs or headers the type isn't implicit: 
  * /employers/0123456789 and /employers/123456789 => employer id can be both interpreted as string or integer
  * when parsing params in URL, only server is affected, for HTTP headers both server and client may be affected

**4. Visual verification of length**

Example: mandatory length 10 for cbe number is handy to avoid having to count the number of digits to distinguish between enterprise and establishment unit.

**5. Compatibility**

String for all numerical ids goes against the stream - it is big departure from existing systems and habits (e.g. GenderCode).

**6. Simple guideline**

Guidelines should be easy to understand

# Evaluation

Impact when requirement not satisfied:
* Avoid non-intentional usage of identifiers
  * choice of string or integer doesn't do much in avoiding non-intentional usage (e.g. still easy to parse SSIN as string)
* Compatibility:
  * backwards compatibility shouldn't be of importance when defining new standards
  * may be of importance for compatibility with international standards

Evaluation of options:
* non-significant leading zeros => integer
* conversion errors => string (importance of URL/headers)

Any guidelines will only apply to existing numerical identifiers or codes. 
When designing the structure new codes and identifiers, we advise to apply these guidelines:
* use a string-based format: uuid, uri, string enum or other
* multiple string representations of a single code/identifier shouldn't be allowed (leading zeros, spaces)
* No business meaning should be attributed to parts of the identifier. This should be captured in separate data fields. Parts with technical meaning like checksum is allowed.
  * note: some identifiers in the guide have been constructed with parts with some business meaning (e.g problem type identifiers), but no application logic should depend on this