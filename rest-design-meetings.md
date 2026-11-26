Older meeting reports: 

* [Meetings 2025 and 2026](Meetings-2025-2026)
* [Meetings 2023 and 2024](Meetings-2023-2024)
* [Meetings 2021 and 2022](Meetings-2021-2022)
* [Meetings 2019 and 2020](Meetings-2019-2020)
* [Meetings 2017 and 2018](Meetings-2017-2018)

## Meeting 2027-02-19

Draft agenda

* WG status:
  * evolution of open issues:
    * x open issues: y [new](https://github.com/belgif/rest-guide/issues?q=is%3Aissue+state%3Aopen), z [closed](https://github.com/belgif/rest-guide/issues?q=is%3Aissue+state%3Aclosed+sort%3Aupdated-desc) (to be completed)
  * REST guide, common openapi schemas and tooling updates:
    * update of REST guide (to be published)
    * update of openapi-common (to be published)
    * update of openapi-person-identifier (to be published)
  * cloudevents WG:  (to be completed)
    * meetings: https://github.com/belgif/openapi-cloudevents/wiki/Meetings
    * REST protocol aspects (webhook vs pull-style, ACK, fault handling, ...)
* New issues: 
  * (to be completed)
* Issues ready to discuss:
  * [#332](https://github.com/belgif/rest-guide/issues/332) Additional alternatives to sensitive data in URLs
  * [#258](https://github.com/belgif/rest-guide/issues/258) Clarifications on resource linking
  * [#105](https://github.com/belgif/rest-guide/issues/105) Composite keys
* Plan next meeting => 2027-04-x ?

## Meeting 2026-11-25

* WG status:
  * evolution of open issues:
    * 51 open issues: 5 [new](https://github.com/belgif/rest-guide/issues?q=is%3Aissue+state%3Aopen), 4 [closed](https://github.com/belgif/rest-guide/issues?q=is%3Aissue+state%3Aclosed+sort%3Aupdated-desc)
  * REST guide, common openapi schemas and tooling updates:
    * update of REST guide 2026-9-12 with new look - [changelog](https://www.belgif.be/specification/rest/api-guide/changelog.html) 
      * also includes updates of examples: absolute URIs that aren't clickable (except problem types), remove "self" link from most examples, persons -> organizations
    * [openapi-overlay-maven-plugin 1.0.0](https://github.com/belgif/openapi-overlay-maven-plugin/releases/tag/v1.0.0)
    * [belgif-rest-problem-java 0.24.0](https://github.com/belgif/rest-problem-java/releases)
  * Pull requests:
    * PR [#330](https://github.com/belgif/rest-guide/pull/330) Dedicated page on representing sensitive data
    * [PR openapi-person-identifier #24](https://github.com/belgif/openapi-person-identifier/pull/24) deprecate SSIN url params
  * cloudevents WG: 
    * meetings: https://github.com/belgif/openapi-cloudevents/wiki/Meetings
    * many updates in last REST guide update
    * upcoming change on `dataschema` attribute
    * openapi-cloudevents will become openapi-async
    * call for participation on next meetings on REST protocol aspects (webhook vs pull-style, ACK, fault handling, ...)
* New issues:
  * [#314](https://github.com/belgif/rest-guide/issues/314) bulk (batch) operations
  * [#315](https://github.com/belgif/rest-guide/issues/315) Add index page
  * [#316](https://github.com/belgif/rest-guide/issues/316) Hide API authoring guidelines for direct links to problem descriptions
  * [#323](https://github.com/belgif/rest-guide/issues/323) Designing user-specific resources
  * [#332](https://github.com/belgif/rest-guide/issues/332) Additional alternatives to sensitive data in URLs
* Issues discussed:
  * [#332](https://github.com/belgif/rest-guide/issues/332) Additional alternatives to sensitive data in URLs
  * [openapi-common #9](https://github.com/belgif/openapi-common/issues/9) Standardized HTTP request and response headers
* Plan next meeting => 2027-02-19 14h

## Meeting 2026-09-23

* WG status:
  * evolution of open issues:
    * 50 open issues: 3 new, 0 closed
  * REST guide, common openapi schemas and tooling updates:
    * update of REST guide 2026-06-12 - [changelog](https://www.belgif.be/specification/rest/api-guide/#changelog) 
    * [belgif-rest-guide-validator 3.5.0 and 3.5.1](https://github.com/belgif/rest-guide-validator/releases)
    * [belgif-rest-problem-java 0.23.0](https://github.com/belgif/rest-problem-java/releases)
  * Pull requests:
    * [PR #293](https://github.com/belgif/rest-guide/pull/293) and [openapi-problem #35](https://github.com/belgif/openapi-problem/pull/35) JSON Pointer in Problems
    * [PR #302 Generalize API versioning rules to cover AsyncAPI](https://github.com/belgif/rest-guide/pull/302)
    * [PR #305 no restrictions on additionalProperties](https://github.com/belgif/rest-guide/pull/305)
  * cloudevents WG: 
    * meetings: https://github.com/belgif/openapi-cloudevents/wiki/Meetings
     * unreleased changes from the cloudevents working group: 
        * new `type` naming convention, size of async msgs, async problem replies, CloudEvent `specversion`, handling unknown context attributes
        * versioning guidelines (see PR)
     * upcoming discussions on REST async protocol standardization (pull+webhook)
* New issues:
   * [#292](https://github.com/belgif/rest-guide/issues/292) Improve REST guide chapter organization
   * [#298](https://github.com/belgif/rest-guide/issues/298) `$ref` should target definitions under `/components`
   * [#300](https://github.com/belgif/rest-guide/issues/300) rework guide for sensitive data operations
* Issues discussed:
  * [#298](https://github.com/belgif/rest-guide/issues/298) `$ref` should target definitions under `/components`
  * [PR #291](https://github.com/belgif/rest-guide/pull/291) Multi-page REST guide with menu structure
    * + [#292](https://github.com/belgif/rest-guide/issues/292) Improve REST guide chapter organization
  * [#240 sensitive data in URLs](https://github.com/belgif/rest-guide/issues/240) and [#300](https://github.com/belgif/rest-guide/issues/300) rework guide for sensitive data operations incl PR [#306](https://github.com/belgif/rest-guide/pull/306)
  * [#42](https://github.com/belgif/rest-guide/issues/42) Terminology: document vs. entity and filter vs. search incl. draft PR [#304](https://github.com/belgif/rest-guide/pull/304)
  * [#263](https://github.com/belgif/rest-guide/issues/263) Search controller resource for complex queries on a collection
  * [#305](https://github.com/belgif/rest-guide/pull/305) Recommend against restrictions on additionalProperties
* Plan next meeting => 2026-11-25

## Meeting 2026-06-10

* WG status:
  * evolution of open issues:
    * 47 open issues: 1 new, 3 closed
  * REST guide, common openapi schemas and tooling updates:
    * update of REST guide v2026.04 - [changelog](https://www.belgif.be/specification/rest/api-guide/#changelog)
    * [rest-problem-java 0.22.0](https://github.com/belgif/rest-problem-java/releases)
    * [rest-guide-validator 3.4 release](https://github.com/belgif/rest-guide-validator/releases)
    * [openapi-cloudevents 1.1.0](https://github.com/belgif/openapi-cloudevents/releases)
    * [openapi-common 1.6.0](https://github.com/belgif/openapi-common/releases)
  * Pull requests:
    * [PR #282](https://github.com/belgif/rest-guide/pull/282) avoid sensitive data in URLs and HTTP headers
    * [PR #281](https://github.com/belgif/rest-guide/pull/281) Reference the schema examples for Pagination 
    * [PR #283](https://github.com/belgif/rest-guide/pull/283) Align MUST,SHOULD, etcetera with RFC and validator
  * cloudevents: 
    * meetings: https://github.com/belgif/openapi-cloudevents/wiki/Meetings
    * [PR #287](https://github.com/belgif/rest-guide/pull/287) Async Problem replies
    * [PR #286](https://github.com/belgif/rest-guide/pull/286) Size of an async message 
    * [PR #285](https://github.com/belgif/rest-guide/pull/285) `specversion` attribute and handling unknown attributes
    * [PR #284](https://github.com/belgif/rest-guide/pull/284) New naming convention for `type`
* New issues:
  * [#290](https://github.com/belgif/rest-guide/issues/290) JsonPointer in Problem responses
* Issues discussed:
  * [draft PR #291](https://github.com/belgif/rest-guide/pull/291) Multi-page REST guide with menu structure
  * [#290](https://github.com/belgif/rest-guide/issues/290) JsonPointer in Problem responses
  * [#42](https://github.com/belgif/rest-guide/issues/42) Terminology: document vs. entity and filter vs. search
* Plan next meeting => 2026-09-23

## Meeting 2026-04-22

* WG status:
  * evolution of open issues:
    * 49 open issues: 3 new, 2 closed
  * REST guide, common openapi schemas and tooling updates:
    * update of REST guide v2026.02 - [changelog](https://www.belgif.be/specification/rest/api-guide/#changelog)
    * [openapi-organization 2.0.0](https://github.com/belgif/openapi-organization/releases/tag/v2.0.0) with changes on NACE codes
    * [openapi-cloudevents 1.0.0](https://github.com/belgif/openapi-cloudevents/releases)
    * [rest-problem-java 0.21.0](https://github.com/belgif/rest-problem-java/releases)
    * [rest-guide-validator 3.3.0](https://github.com/belgif/rest-guide-validator/releases)
  * Pull requests:
    * [PR openapi-common #38](https://github.com/belgif/openapi-common/pull/38) for [openapi-common #11 OffsetPaginatedCollection example schema](https://github.com/belgif/openapi-common/issues/11)
    * [PR #278](https://github.com/belgif/rest-guide/pull/278) for [#199 Querying across child resources of different parents](https://github.com/belgif/rest-guide/issues/199)
    * [PR openapi-common #17](https://github.com/belgif/openapi-common/pull/37/changes) PhoneNumber
    * [PR #271](https://github.com/belgif/rest-guide/pull/271) discriminator guidelines
    * WIP [PR #228](https://github.com/belgif/rest-guide/pull/228) Add list of organizations endorsing the REST guide
  * cloudevents: 
    * meetings: https://github.com/belgif/openapi-cloudevents/wiki/Meetings
    * `service` attribute is kept as recommended (= belgif extension upon cloudevents); required in schema 
    * unpublished REST guide changes: [PR #273 - immutability of an async msg](https://github.com/belgif/rest-guide/pull/273/changes), [PR #256 - idempotency and (no) ordering guarantee](https://github.com/belgif/rest-guide/pull/256/changes)
  * FedVoc WG status
* New issues:
  * [#274](https://github.com/belgif/rest-guide/issues/274) Amend rule on schema `title` to allow exception
  * [#276](https://github.com/belgif/rest-guide/issues/276) ordering guarantee of query parameters
  * [#277](https://github.com/belgif/rest-guide/issues/277) Search period in query parameters
* Issues discussed:
  * [openapi-common #9](https://github.com/belgif/openapi-common/issues/9) Standardized HTTP request and response headers
  * [#240](https://github.com/belgif/rest-guide/issues/240) Avoiding sensitive data in URLs
* Plan next meeting => 2026-06-10 14h

## Meeting 2026-02-13

* WG status:
  * evolution of open issues:
    * 51 open issues: 4 new, 1 closed
      * Closed issues: [#252](https://github.com/belgif/rest-guide/issues/252) w3c-tracing
  * REST guide, common openapi schemas and tooling updates:
    * update of REST guide published 2025-11-26 - [changelog](https://www.belgif.be/specification/rest/api-guide/#changelog)
    * [openapi-healthcare 1.1.0](https://github.com/belgif/openapi-healthcare/releases) adding NihdiCompetenceCode
  * Pull requests:
    * [PR #260](https://github.com/belgif/rest-guide/pull/260) for [#255](https://github.com/belgif/rest-guide/issues/255) Test allOf and oneOf guidelines with validator tooling
    * [PR #261](https://github.com/belgif/rest-guide/pull/261) for [#152](https://github.com/belgif/rest-guide/issues/152#issuecomment-3307421380) description and summary in OpenAPI and for [#176](https://github.com/belgif/rest-guide/issues/176) Allow some use of `title` in schemas
    * [openapi-organization PR #11](https://github.com/belgif/openapi-organization/pull/11) refactoring of NACE codes, support NACEBEL 2025 and NACE EU Rev 2.1
* New issues:
  * [#263 Search controller](https://github.com/belgif/rest-guide/issues/263)
  * [#266 Problem response when payload is invalid for content-type](https://github.com/belgif/rest-guide/issues/266)
  * [#267 Relax rule on using UUIDs as BelGov-Trace-Id](https://github.com/belgif/rest-guide/issues/267)
  * [#269 Problem response without body + schema validation](https://github.com/belgif/rest-guide/issues/269)
* Issues ready to discuss:
  * status update of:
    * cloudevents: 
      * meetings: https://github.com/belgif/openapi-cloudevents/wiki/Meetings
      * discussion on schema for batch/bulk and `service` context attribute
    * rest-problem-java: [multiple releases](https://belgif.github.io/rest-problem-java/latest/#_release_notes) (0.18 ... 0.20.1 ) 
      * spring boot 4 and Jackson 3 support (spring boot 2 dropped)
      * support for links (href) to issue type documentation
      * various fixes and framework integration improvements
    * rest-guide-validator: 3.2.0 and 3.2.1 released
      * allOf rule validation
      * validate `default` value against schema
      * validate composite schemas aren't conflicting
      * various fixes
      * WIP oneOf rule validation awaiting [PR #260](https://github.com/belgif/rest-guide/pull/260) rest-guide update
    * WIP [PR #228](https://github.com/belgif/rest-guide/pull/228) Add list of organizations endorsing the REST guide
  * [#199](https://github.com/belgif/rest-guide/issues/199) Querying child resources
  * [openapi-common #11](https://github.com/belgif/openapi-common/issues/11) OffsetPaginatedCollection example schema 
  * [openapi-common #9](https://github.com/belgif/openapi-common/issues/9) Standardized HTTP request and response headers
  * [#258](https://github.com/belgif/rest-guide/issues/258) Clarifications on resource linking
  * [#105](https://github.com/belgif/rest-guide/issues/105) Composite keys
* Plan next meeting => 2026-04-22 13h

## Meeting 2025-11-21
* WG status:
  * evolution of open issues:
    * 48 open issues: 2 new, 4 closed. 
      * Closed issues: #181 (discriminator, oneOf, allOf, inheritance), #173 (phase out OpenAPI 2.0), #236 (i18n improvements), #125 (doc for issue types)
      * also closed [openapi-common #27](https://github.com/belgif/openapi-common/issues/27) Cannot make href property required
  * REST guide, common openapi schemas and tooling updates:
    * update of REST guide published 2025-09-24 - [changelog](https://www.belgif.be/specification/rest/api-guide/#changelog)
    * [openapi-healthcare #11](https://github.com/belgif/openapi-healthcare/pull/11) NihdiCompetenceCode
  * Pull requests:
    * [PR #238](https://github.com/belgif/rest-guide/pull/238) CloudEvents guidelines
    * [PR #253](https://github.com/belgif/rest-guide/pull/253) for [#252](https://github.com/belgif/rest-guide/issues/252) W3C Trace Context and baggage
* New issues:
  * [#255](https://github.com/belgif/rest-guide/issues/255) Test allOf and oneOf guidelines with validator tooling
  * [#258](https://github.com/belgif/rest-guide/issues/258) Clarifications on resource linking
* Issues discussed:
  * status update of:
    * cloudevents:
      * meetings: https://github.com/belgif/openapi-cloudevents/wiki/Meetings
      * merged [PR #16](https://github.com/belgif/openapi-cloudevents/pull/16) Add schemas with belgif extension attributes
      * REST guide [PR #238](https://github.com/belgif/rest-guide/pull/238)
    * [#19](https://github.com/belgif/rest-guide/issues/19) example API
    * rest-problem-java: 
      * WIP spring boot 4 and Jackson 3 support
      * support for links (href) to issue type documentation (not yet released)
    * rest-guide-validator: WIP for allOf and oneOf rules; fixes for specific errors when resolving external files
    * WIP [PR #228](https://github.com/belgif/rest-guide/pull/228) Add list of organizations endorsing the REST guide
  * [#152](https://github.com/belgif/rest-guide/issues/152#issuecomment-3307421380) description and summary in OpenAPI
  * [#255](https://github.com/belgif/rest-guide/issues/255) Test allOf and oneOf guidelines with validator tooling
  * [#89](https://github.com/belgif/rest-guide/issues/89) OpenAPI 3.2
  * Postponed - next on backlog: 
    * [#199](https://github.com/belgif/rest-guide/issues/199) Querying child resources
    * [#233](https://github.com/belgif/rest-guide/issues/233) WG organization (mail jpraet of 13/3)
    * [#11](https://github.com/belgif/openapi-common/issues/11) OffsetPaginatedCollection example schema 
    * [#9](https://github.com/belgif/openapi-common/issues/9) Standardized HTTP request and response headers
    * [#105](https://github.com/belgif/rest-guide/issues/105) Composite keys
* Plan next meeting: 2026-01-30 14h (_update_: rescheduled to later date)

## Meeting 2025-09-19
* WG status:
  * evolution of open issues:
    * 50 open issues: 7 new, 1 closed  
  * REST guide, common openapi schemas and tooling updates:
    * update of REST guide published on 2025-06-16 - [changelog](https://www.belgif.be/specification/rest/api-guide/#changelog)
    * [openapi-healthcare #11](https://github.com/belgif/openapi-healthcare/pull/11) NihdiCompetenceCode
  * Pull requests:
    * [PR #228](https://github.com/belgif/rest-guide/pull/228) List of organizations that endorse Belgif REST guidelines
    * [PR #241](https://github.com/belgif/rest-guide/pull/241) Apply OAS terminology
    * [PR #243](https://github.com/belgif/rest-guide/pull/243) for [#181](https://github.com/belgif/rest-guide/issues/181) Recommended use of discriminator, oneOf, inheritance
    * [PR #245](https://github.com/belgif/rest-guide/pull/245) URLs providing documentation of input validation issue types
    * [PR #246](https://github.com/belgif/rest-guide/pull/246/files?short_path=04fa448#diff-04fa44845484fe1e6a953badd61c948ff6994a36263bae2689f38ef2a46f168a) for [#236](https://github.com/belgif/rest-guide/issues/236) Improve guidelines for use of language
    * [PR #253](https://github.com/belgif/rest-guide/pull/253) for [#252](https://github.com/belgif/rest-guide/issues/252) W3C Trace Context and baggage
* Closed issues:
  * [#224](https://github.com/belgif/rest-guide/issues/224) Always prefix identifiers in path for consistency
  * [#242](https://github.com/belgif/rest-guide/issues/242) REST resource with partial response (new issue)
* New issues:
  * [#240](https://github.com/belgif/rest-guide/issues/240) Avoiding personal information in URLs
  * [#247](https://github.com/belgif/rest-guide/issues/247) Using PATCH without JSON merge patch
  * [#248](https://github.com/belgif/rest-guide/issues/248) Reconsider the use of 30x redirection
  * [#249](https://github.com/belgif/rest-guide/issues/249) Revamp Long-running Tasks guidelines and examples
  * [#252](https://github.com/belgif/rest-guide/issues/252) W3C Trace Context and baggage
  * [#254](https://github.com/belgif/rest-guide/issues/254) OpenAPI-valid REST API requests and responses
  * [rest-guide-validator #118](https://github.com/belgif/rest-guide-validator/issues/118) Global x-ignore-rules
  * [rest-guide-validator #114](https://github.com/belgif/rest-guide-validator/issues/114) HTTP Header naming and tracing headers
* Issues discussed:
  * status update of:
    * cloudevents:
      * 1 meeting: https://github.com/belgif/openapi-cloudevents/wiki/Meetings
      * [cloudevents PR #6](https://github.com/belgif/openapi-cloudevents/pull/6) Extensible CloudEvents schema - merged
      * [PR #16](https://github.com/belgif/openapi-cloudevents/pull/16) Add schemas with belgif extension attributes
      * REST guide [PR #238](https://github.com/belgif/rest-guide/pull/238)
    * [#19](https://github.com/belgif/rest-guide/issues/19) example API
    * validation library (smalsutils-validation)
* Plan next meeting: 2025-11-21 14h

## Meeting 2025-06-13
* WG status:
  * styleguide, common openapi schemas and tooling updates:
    * rest-guide-validator 3.0.0 and 3.0.1
    * [openapi-healthcare #11](https://github.com/belgif/openapi-healthcare/pull/11) NihdiCompetenceCode
    * rest-problem-java 0.17 
  * Pull requests reviewed:
    * [#229](https://github.com/belgif/rest-guide/pull/229) Update 409 Conflict description
    * [#230](https://github.com/belgif/rest-guide/pull/230) Describe compatibility problems with escaped slash values #230
    * [#231](https://github.com/belgif/rest-guide/pull/231) for [#224](https://github.com/belgif/rest-guide/issues/224) Always prefix identifiers in path for consistency
    * [#232](https://github.com/belgif/rest-guide/pull/232) for [#126](https://github.com/belgif/rest-guide/issues/126) invalidInput issue type
* New issues:
  * [#236](https://github.com/belgif/rest-guide/issues/236) Improve guidelines for use of language
* Issues ready to discuss:
  * status update of:
    * cloudevents:
      * 2 meetings: https://github.com/belgif/openapi-cloudevents/wiki/Meetings
      * [PR #238](https://github.com/belgif/rest-guide/pull/238)
    * discussions: [#237](https://github.com/belgif/rest-guide/discussions/237) Resource with multiple unique ids
  * validation library (smalsutils-validation)
  * [#228](https://github.com/belgif/rest-guide/pull/228) REST guide promotion
  * [#181](https://github.com/belgif/rest-guide/issues/181) Recommended use of discriminator, oneOf, inheritance
    * [cloudevents PR #6](https://github.com/belgif/openapi-cloudevents/pull/6) depending on it - Extensible CloudEvents schema
  * [#105](https://github.com/belgif/rest-guide/issues/105) Composite keys
  * [#199](https://github.com/belgif/rest-guide/issues/199) Querying child resources
  * [#233](https://github.com/belgif/rest-guide/issues/233) WG organization (mail jpraet of 13/3)
* Plan next meeting: 2025-09-19 14h

## Meeting 2025-03-28
* WG status:
  * evolution of open issues:
    * 46 open issues: 2 new, 2 closed  
  * styleguide, common openapi schemas and tooling updates:
    * new release 2025-01-28 of REST guide - [changelog](https://www.belgif.be/specification/rest/api-guide/#changelog)
  * Pull requests:
    * [#218](https://github.com/belgif/rest-guide/pull/218/files) removal of OpenAPI 2.0 support
    * Note: [#217](https://github.com/belgif/rest-guide/issues/217) Representing operation can not be executed due to resource state (409) - didn't need change in guide
* New issues:
  * [#224](https://github.com/belgif/rest-guide/issues/224) Always prefix identifiers in path for consistency
  * [#226](https://github.com/belgif/rest-guide/issues/226) request timeout propagation
* WG organization (mail jpraet of 13/3) => new issues and will be created + put on agenda for a next meeting
* Issues ready to discuss:
  * status update of:
    * [GitHub Discussions](https://github.com/belgif/rest-guide/discussions)
      * [#225](https://github.com/belgif/rest-guide/discussions/225) Escaped slashes in path parameters
    * [#173](https://github.com/belgif/rest-guide/issues/173) Phase out support for OpenAPI 2.0
    * [openapi-common #10](https://github.com/belgif/openapi-common/issues/10) cloudevents (WIP)
    * rest-guide-validator: properties not nullable, mandatory unique operationId (no release yet)
  * [#126](https://github.com/belgif/rest-guide/issues/126) Standardize validation issues for belgif types
  * [#105](https://github.com/belgif/rest-guide/issues/105) Composite keys
* Plan next meeting: 2025-06-13 14h
* meeting dedicated for CloudEvents will be organized (date TBD)

## Meeting 2025-01-24
* WG status:
  * evolution of open issues:
    * 46 open issues: 1 new, 5 closed  
  * styleguide, common openapi schemas and tooling updates:
    * new release 2024-12 of REST guide - [https://www.belgif.be/specification/rest/api-guide/#changelog](changelog)
    * [belgif/rest-guide-validator](https://github.com/belgif/rest-guide-validator/releases) 2.2: Windows installer (w/o Maven), new rules, improvements
    * no new openapi release - [belgif-openapi issues](https://github.com/orgs/belgif/projects/3/views/1)
    * [rest-problem-java 0.12.0 and 0.13.0](https://github.com/belgif/rest-problem-java/releases): internationalization, referencedResourceNotFound, Quarkus JVM mode support, Spring compatibility fixes and other improvements
  * Pull requests:
    * [#214](https://github.com/belgif/rest-guide/pull/214) for `referencedResourceNotFound` (part of #126) and #202 (404 for child resources)
    * [#215](https://github.com/belgif/rest-guide/pull/215) for #204: error info in WWW-Authenticate response header
    * [#216](https://github.com/belgif/rest-guide/pull/216) for #205: fallback for language negotiation
* New issues:
    * [#217](https://github.com/belgif/rest-guide/issues/217) (replacing [#185](https://github.com/belgif/rest-guide/issues/185) + part of [#126](https://github.com/belgif/rest-guide/issues/126)): Representing operation can not be executed due to resource state
* Issues:
  * status update of:
    * [GitHub Discussions](https://github.com/belgif/rest-guide/discussions)
  * [#217](https://github.com/belgif/rest-guide/issues/217) (replacing [#185](https://github.com/belgif/rest-guide/issues/185)): Representing operation can not be executed due to resource state (409 Conflict)
  * [#173](https://github.com/belgif/rest-guide/issues/173) Phase out support for OpenAPI 2.0
* next meeting: 2025-03-28 14h
