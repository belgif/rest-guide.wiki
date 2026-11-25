# Alternatives for sensitive data in URLs

related issue: [#240](https://github.com/belgif/rest-guide/issues/240)

## Problem description

Sensitive data should not be part of URL in REST APIs

Exposure risks: Referer Header, Browser History, Browser Cache, Shoulder Surfing, Web Logs (i.e. web server access logs) or otherwise recorded in other sources.

Related industry guidelines:
* https://owasp.org/www-community/vulnerabilities/Information_exposure_through_query_strings_in_url
* https://cwe.mitre.org/data/definitions/598.html
* ASVS 5.0 14.2.1 - https://github.com/OWASP/ASVS/blob/v5.0.0/5.0/en/0x23-V14-Data-Protection.md#v142-general-data-protection 

Use context:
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

## Alternatives

A) Omit sensitive data altogether from exchange (data minimization) in use cases where this is possible

E.g. if user may only access his own data in a Backend-For-Frontend API e.g. `GET /accounts/me` with the user identifier retrieved from access token, instead of passing the user's identifier explicitly in the request.

* this is not always a possibility, it depends on the API's functional requirements
* preferred solution when possible

B) POST with request body
  * readability of operations
    * no longer a unique URI per document resource, need to check additional operation description (suffix or input parameters)
    * unexpected RESTful HTTP method - POST used when no side-effects and idempotent; loss of semantics (need to check operation path to distinguish type of interaction)
  * no linking to resource URI or automatic caching (but caching for sensitive data should usually be an explicit decision)

C) GET with pseudonymized identifier in URL. A pseudonym is used in message bodies as well, except for the (de)pseudonymization calls exchanging the sensitive identifier with the pseudonym.

  * makes the API also reusable for use cases when clients shouldn't have access to the sensitive identifier
  * solution is not applicable when the sensitive data isn't an identifier or code (e.g. search parameters on part of a person's name or address)
  * complies with normal GET HTTP method semantics, allowing to more easily distinguish consultation calls from other types of interaction (e.g. for auditing and abuse detection)
  * only within the validity scope and lifecycle of the pseudonym, the resource is represented by a unique URI (caching or linking possible)
  * development more costly to implement (de)pseudonymization, both at clients and server
    * less costly for Backend-For-Frontend API (BFF), where pseudonymized identifier's validity scope can be linked to a user session
    * for system-to-system, usually stateless so validity scope of pseudonyms harder to define and manage
  * can have a performance impact for the additional (de)pseudonymization calls, depending on their frequency
  * It is easier to secure only the (de)pseudonymization interactions than when sensitive data is scattered across operations (e.g. verify their message bodies are not logged)

D) accept exposure risk and allow privacy-sensitive data in URL
  * this choice requires sufficient motivation (against ASVS guidelines)
  * additional measures necessary to mitigate exposure risk on logs (both client(s) and server) e.g. filtering of web logs, log and limit access to the web logs
    * these measures may be costly and hard to keep updated during infrastructure evolution, especially when all infrastructure isn't centrally managed (e.g. external clients or shared infra)

## Discarded options

Following options are not considered a viable alternative to sensitive data in a URL:

a) GET with sensitive data in HTTP headers 
  * against usual URL semantics: URL is not unique per resource (no linking) and URL alone is insufficient as a cache key
      * workaround for caching: add header 'Vary: <RequestHeaderNameWithSensitiveData>' in each response
  * advantage: distinguish consultation calls from others based on HTTP method (for auditing and abuse detection)
  * headers may still be logged in access logs, but less frequently than URL (only Authorization header is guaranteed filtered)
     * headers should only be logged when whitelisted 
  * against normal HTTP header usage: usually only used for (orthogonal) non-functional requirements. 

b) GET with request body => often body is blocked and not well supported by frameworks

c) QUERY method => good solution but too new, not yet well supported by frameworks and middleware
  * Also, this solution is very similar to POST, and while it doesn't have the same drawbacks of caching & side-effects
  * it doesn't offer a solution for identifiers in resource URIs, only for search query parameters