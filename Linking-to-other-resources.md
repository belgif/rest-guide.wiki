related to issue: [#258](https://github.com/belgif/rest-guide/issues/258)

## AS-IS

Rule [[hyp-links]](https://www.belgif.be/specification/rest/api-guide/#rule-hyp-links):

> When referencing another resource within the same API, a link SHOULD be added using the `href` attribute.

`self`-links are optional

For collection resources (`items` in response): "In these objects, a href property MUST be present with a link to the resource."

## Considerations

The AS-IS rules don't seem to be strictly followed in practice because of various reasons:

* (-) Linking increases server-side complexity: additional logic is required to construct the absolute URIs
  * absolute URIs need to be correct if the API is behind a reverse proxy that rewrites the URL
  * relative URIs aren't recommended because resolving them correctly is error-prone
* (-) Including links increases the size and readability of a message, especially when there a lot of properties with codes (refData)
  * example: ```economicActivity: { "code": "03.1", "href": "https://example.org/myApi/v1/refData/economicActivities/03.1"}``` vs ```"economicActivity": "03.1"```
 * (+) though the former option is more easy to extend with inline additional attributes: ```"description": "fishing"``` within `economicActivity` vs sibling ```"economicActivityDescription": "fishing"``` next to `economicActivity`

* (+) a bit easier to use in some clients (construct URLs from path template instead of href)
  * no need to construct URI in client from template
  * but this is not applicable for clients that generate client code from OpenAPI
* (-) but: the client still needs to use the resource identifier instead of a link when additional query params are needed (e.g. to include/exclude/embed some data, or allow to traverse directly to child resources)

[Some](https://cloud.google.com/blog/products/application-development/api-design-why-you-should-use-links-not-keys-to-represent-relationships-in-apis) argue that linking decreases coupling because less path templates have to be documented. However:
* OpenAPI still documents the linked operation's expected response format
* without URI obfuscation (which introduces complexity), it's not possible to prevent clients from using the path templates
* for document resources with a business identifier, it still makes sense to expose the path template

TODO: for cursor-based pagination links (e.g. "next"), how do clients generated from OpenAPI handle it? 
Do they extract it from the "next" value using regexp? For offset-based pagination, it can be calculated.

## Possible changes

TO DISCUSS

* Href (in both collections as other resource references like refData): "MAY" instead of "SHOULD"?
* Keep links for pagination, but in case of cursor-based, also include cursor value separately?
* Links are required when using the "embed" pattern.

