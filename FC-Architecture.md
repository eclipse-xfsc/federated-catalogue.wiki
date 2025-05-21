This page provides a high-level overview of the architecture of the Federated Catalogue.
It refers to specific sections of the [Federated Catalogue Architecture Document](https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html) for details.

![image](uploads/a2a8252c76bf45cfb7295d68e2cb89a9/image.png)

Where the components are:

- [Portal](https://gitlab.eclipse.org/eclipse/xfsc/por) - the GAIA-X LOT13 implementation
- [Authentication](https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_authentication) & [Authorization](https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_authorization) - implemented with external IAM system, integrated with GAIA-X LOT1 [Authentication & Authorization Service](https://gitlab.eclipse.org/eclipse/xfsc/authenticationauthorization/-/tree/main/doc)
- [Catalogue REST API](https://gitlab.eclipse.org/eclipse/xfsc/cat/fc-service/-/blob/main/openapi/fc_openapi.yaml) - the public FC communication layer
- [User and Session Management](https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_list_of_user_runtime_scenarios) - includes Participant and Role management as well
- SD Storage, i.e.,
  - the original Self-Descriptions as [files](https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_file_store) (Verifiable Presentations serialized as JSON-LD)
  - [metadata](https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_metadata_store) about the SDs
- [Schema Management](https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_schema_management_store)
- [SD Verification](https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_verification_service) in a [multi-step procedure](https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_verify_self_description) addressing
  - both w.r.t. Trust, and 
  - Semantics (i.e., validation against the schema)
- [SD Graph](https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_graph_database), including
  - the [Graph Store](https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_graph_store), and
  - the [Query interface](https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_query_the_catalogue)
  - the [sample graph queries](https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_example_queries) (openCypher)
- Inter-Catalogue Synchronization - left for the next implementation phase

All Catalogue components are implemented in Java, in multi-module Maven project with the following structure:
![image](uploads/6c1a8594bb40763d9a140e7a395faac1/image.png)

For the Catalogue administration and deployment details see
- the [Catalogue Deployment View](https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#section-deployment-view)
- the [Catalogue Installation & Configuration](Installation & Configuration Guide)
