related issue: [#240](https://github.com/belgif/rest-guide/issues/240)

Related industry guidelines:
* https://owasp.org/www-community/vulnerabilities/Information_exposure_through_query_strings_in_url
* https://cwe.mitre.org/data/definitions/598.html
* ASVS 5.0 14.2.1 - https://github.com/OWASP/ASVS/blob/v5.0.0/5.0/en/0x23-V14-Data-Protection.md#v142-general-data-protection 

Exposure risks: Referer Header, Browser History, Browser Cache, Shoulder Surfing, Web Logs (i.e. web server access logs) or otherwise recorded in other sources.

Context:
* sensitive data used as:
  * search criteria e.g. person name or address; otherwise represented in URL query parameters
  * identifier for an entity (e.g. person identifier); otherwise represented as URL path parameters
* use case A: reusable REST APIs between external organizations
* use case B: non-reusable BFF REST APIs used by end user's browsers
* considerations: 
  * client environment not under control of the API provider
  * REST APIs can be reused and repackaged in other REST APIs e.g. part of a reusable API repackaged in a BFF REST API. Consistent guidelines across APIs reduce integration costs

Alternatives:
* POST with request body
  * unexpected RESTful HTTP method usage - POST used when no side-effects and idempotent => impact on capabilities to audit (TBC)
  * no linking to resource URI or automatic caching (but caching for sensitive data should usually be an explicit decision)
* QUERY method => too new, still unsupported
* GET with sensitive data not in clear in URL
  * tradeoff with usual GET semantics: GET on URL repeatable with same response, URL = cache key but no unique URI per resource
  * advantage: distinguish consultation calls from others (for auditing and abuse detection)
        => TBC - real-word examples? (improper GET usage also a risk). 
  * a) with HTTP Headers
     * headers can still be part of access logs, but less frequently than URL (only Authorization header is guaranteed filtered)
     * tradeoff with normal HTTP header usage: usually only used for (orthogonal) non-functional requirements. 
     * workaround for caching: add header 'Vary: <RequestHeaderName>' in each response
  * b) with request body => often body is blocked or not well supported (TBC)
  * c) with pseudonymized (or encrypted) identifier in URL
     * development more costly because of the need to encode/decode pseudonym
 