# Scope

Establish guidelines whether/when to use integer- or string-based types for numerical codes and identifiers.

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

* MunicipalityCode: numerical 5 digits
* CountryNisCode: numerical 3 digits
* EmployerId (beta): string with pattern '^5?\d{9}$'  - optional first digit 5 indicates a provisional NSSO number

# Considerations

1. on identifiers (@bertvannuffelen):

When it comes to identifiers I think we cannot treat them as numericals by default. I think we should always treat them as a character sequence.

Operations like +, -, *, /, mod are not defined for identifiers. So we should not treat them as numericals.
If identifiers have some internal structure like containing a checksum, then this can be expressed somehow. That is then an operator for that kind of identifiers.

By treating it as an identifier we also ensure data interoperability because applications are not using it in an non-intentional usage. Like e.g. deriving from the identifier the age of person. From a data-perspective that is dangerous.

2. 
* either string with leading zeros mandatory and regexp 
  * user input may need to be pre-processed with zero-left-padding before sending to API
* or integer (implying optional leading zeros) with min and max
  * may encourage unintentional usage (e.g. splitting id, derive age of person)
  * may lead to errors when converted from/to string (e.g. with or without leading zero)

3. Christophe (SFPD): mandatory length 10 for cbe number is handy to avoid having to count the number of digits to distinguish between enterprise and establishment unit.

4. If integer in URLs; multiple representations possible: /employers/0123456789 => should it redirect to /employers/123456789 to keep resource URI unique?

5. String for all numerical ids is going against the stream and a big departure from existing systems and habits (e.g. GenderCode)


