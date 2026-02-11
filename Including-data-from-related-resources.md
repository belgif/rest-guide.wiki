Status: draft

## AS-IS

When consulting a resource, it may be desirable to include a (partial) representation of another resource (other than its URL or identifier) to the response.

The current guidelines recommend use of the `embed` mechanism, instead of inlining these data:

[embedding](https://www.belgif.be/specification/rest/api-guide/#embedding): In order to reduce the number of requests, optional embedding of subresources may be used.

Consultation of a collection is a specific case of this, where data from the individual document resources may be included, either limited inline or the full resource using `embed`:

[[col-repres]](https://www.belgif.be/specification/rest/api-guide/#rule-col-repres)
Each item object MAY be extended with some key business properties, needed for display in a master view.

[[col-embed]](https://www.belgif.be/specification/rest/api-guide/#rule-col-embed)
When the collection items contain few data, you may want to retrieve them in full when getting the collection. In this case, the full representations MUST be included in an 'embedded' property as described in [Embedding resources](https://www.belgif.be/specification/rest/api-guide/#embedding).

## Considerations

Inlining, and even more so embedding, comes with a cost of complexity. 
We could recommend against doing too much premature optimization, and formulate considerations when choosing an option (don't include the data, inline it, or use `embed`)

Consider expected usage of API by client
* Search on Collection: often only used to display overview with some key data, then clicked furhter to individual (GET on document)
* Allow bulk backend processing of many items -> full items
* Could the client maintain a cache of code descriptions (from /refData) so they don't need to be included in each occurrence?
 * for very large refdata lists, it may not be beneficial to cache rarely used codes
	
Risk on too much data in single response; pagination only possible on top level.

Making a couple API calls from front-end to create a page is no performance problem - modern web pages make lots of calls 

Inlining vs embedding
  * inline: to avoid a different schema for POST/PUT, sometimes readOnly can be used
    * e.g. description for code , name alongside ssin
  * Embedding
    * less impact on schema of resource (just combine it using `allOf` with `embedded` property)
    * has advantages for multiple references of same resource
    * more difficult to resolve referenced resources for clients
   
For embedding: single `embedded` list is difficult to use if multiple resource types may be embedded 
    
