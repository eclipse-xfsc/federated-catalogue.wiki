> **Authoritative source**: the architecture is documented in the arc42 document at
> `github.com/eclipse-xfsc/docs/federated-catalogue/src/docs/architecture/`.
> This wiki page is kept only as a short orientation.

The Federated Catalogue is a Java / Spring Boot service composed of several Maven modules (`fc-service-api`,
`fc-service-core`, `fc-service-server`, `fc-service-client`, `fc-graphdb-{neo4j,fuseki}`, `fc-demo-portal`,
`fc-tools/signer`, `fc-test-support`). It exposes a REST API for managing Verifiable Presentations (
Self-Descriptions/credentials),
persists their metadata in PostgreSQL, stores the original VPs as files, and indexes their claims as RDF in a pluggable
graph store (Fuseki by default; Neo4j optionally). Authentication runs through an external Keycloak realm. Verification
is organised around **trust-framework bundles** (e.g. the Gaia-X Loire 2511 ontology) and configurable verification
steps (semantics, schema, VP/VC signatures). Inter-catalogue distributed query is supported via a partners list.

![image](uploads/a2a8252c76bf45cfb7295d68e2cb89a9/image.png)

For details refer to the arc42 chapters.

For installation, configuration parameters, and administration, see:

- [Installation & Configuration Guide](Installation-&-Configuration-Guide)
- [FC Administration Guide](FC-Administration-Guide)
