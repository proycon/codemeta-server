# v0.6.0 - 2026-12-08

* Updated for codemeta 4

# v0.5.1 - 2025-08-18

* Fixed an XSS vulnerability


# v0.5.0 - 2025-03-10

updated to codemetapy v3.0.0 and codemeta v3.0



# v0.4.1 - 2023-11-24

added uvicorn to dependencies



# v0.4.0 - 2023-05-15

* updated to use codemeta2html
* adapted to changes in rdflib-endpoint [#1](https://github.com/proycon/codemeta-server/issues/1)
* moved SPARQL endpoint to /api  instead of /api/sparql
* added example query for SPARQL interface
* implement bache busting for css resources
* added --addcontextgraph


# v0.3.1 - 2023-03-02

* Minor refactoring
* Added codemeta metadata


# v0.3.0 - 2022-10-21

* versioned URLs are now supported (e.g. https://yourdomain/yourtool/someversion) and recommended, non-versioned URLs (https://yourdomain/yourtool) will also work and automatically find and serve the latest version
* include context in main graph (via codemetapy's --includecontext option)
* added --intro parameter to add an introductory text to the index pages
* Added a Makefile with a test target for local testing



# v0.2.0 - 2022-09-05

* added support for obtaining metadata validation reports (CLARIAH/clariah-plus#50)
* added `services/` endpoint for a service-oriented visualisation
* require codemetapy >= 2.2.0



# v0.1.0 - 2022-05-17

First release
