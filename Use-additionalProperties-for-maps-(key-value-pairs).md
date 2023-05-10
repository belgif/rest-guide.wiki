From Smals guideline:

![key value](https://github.com/belgif/rest-guide/assets/7010035/14a77c33-bf35-440c-9020-8fd632164610)

Can we adopt it?
Similar: http://opensource.zalando.com/restful-api-guidelines/#216

Current guideline: https://www.belgif.be/specification/rest/api-guide/#rule-addi-prop

> additionalProperties SHOULD be used exclusively to describe an object representing a map of key-value pairs. The keys of such maps don’t need to respect the naming rules for JSON properties (lowerCamelCase and English).

Possible complications:
* additional metadata on a key or a value
* cases where multiple occurrences of keys are allowed
