related issue: [#240](https://github.com/belgif/rest-guide/issues/240)

Sensitive data should not be part of URL in REST APIs

Exposure risks: Referer Header, Browser History, Browser Cache, Shoulder Surfing, Web Logs (i.e. web server access logs) or otherwise recorded in other sources.

Related industry guidelines:
* https://owasp.org/www-community/vulnerabilities/Information_exposure_through_query_strings_in_url
* https://cwe.mitre.org/data/definitions/598.html
* ASVS 5.0 14.2.1 - https://github.com/OWASP/ASVS/blob/v5.0.0/5.0/en/0x23-V14-Data-Protection.md#v142-general-data-protection 

Context:
* sensitive data used as:
  * search criteria e.g. person name or address; otherwise represented in URL query parameters
  * identifier for an entity (e.g. person identifier); otherwise represented as URL path parameters
* use cases
  * A) reusable REST APIs between external organizations
  * B) non-reusable BFF REST APIs used by end user's browsers
* considerations: 
  * client environment not under control of the API provider
  * REST APIs can be reused and repackaged in other REST APIs e.g. part of a reusable API repackaged in a BFF REST API. Consistent guidelines across APIs reduce integration costs

Exposure risks for these use casess: 
* Referer Header, Browser History, Shoulder Surfing => not applicable for REST JSON APIs. The REST API URLs are not the browser navigation URLs.
* Browser Cache => applicable for BFF APIs
* Web Logs (i.e. web server access logs) or otherwise recorded in other sources => applicable for server, often also Reverse Proxy clients or client application logs
  * e.g. client application -> client RP -> APIGW/RP/WAF -> application  : if sensitive data in URLs => good access controls and filtering necessary on any logs by intermediaries
  * if server provides sensitive data in URLs, client is forced to implement additional measures to filter logs in its own logs

Alternatives:
* POST with request body
  * unexpected RESTful HTTP method usage - POST used when no side-effects and idempotent => impact on capabilities to audit (TBC)
  * no linking to resource URI or automatic caching (but caching for sensitive data should usually be an explicit decision)
* QUERY method => good solution but too new, still unsupported
* GET with sensitive data outside URL
  * tradeoff with usual GET semantics: GET on URL repeatable with same response, URL = cache key but no unique URI per resource
  * advantage: distinguish consultation calls from others (for auditing and abuse detection)
        => TBC - real-word examples? (improper GET usage also a risk). 
  * a) with HTTP Headers => not a good option
     * headers can still be part of access logs, but less frequently than URL (only Authorization header is guaranteed filtered)
         * headers should only be logged when whitelisted -> what's the current practice in third party products?
     * tradeoff with normal HTTP header usage: usually only used for (orthogonal) non-functional requirements. 
     * workaround for caching: add header 'Vary: <RequestHeaderName>' in each response
  * b) with request body => often body is blocked or not well supported (TBC)  => not a good option
* accept exposure risk and allow privacy-sensitive data in URL
* GET with pseudonymized (or encrypted) identifier in URL
  * note: described use cases don't require to hide the sensitive data from clients
  * development more costly because of the need to encode/decode pseudonym
    * especially when sensitive data isn't an identifier (e.g. part of name or address search parameters)
  * advantage: distinguish consultation calls from others (for auditing and abuse detection)
  * depending on validity period and usage scope of the pseudonym, the resource is represented by unique URI (caching or linking possible)
  * confusing when API uses both non-pseudonymized in URL and pseudonymized data in message body

In use cases where only own data may be accessed in BFF e.g. `GET /accounts/me` + identity from access token (= data minimization) 