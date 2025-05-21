Federated Catalogue consists of several components which are deployed in one Kubernetes cluster. The diagram below presents expected deployment scenario where FC is deployed together with other Gaia-X services and integrated with the GXFS Authentication and Authorization Service (AAS) and the GXFS Portal. Both Portal and FC are protected by external IAM system (keycloak from AAS), where FC works as a Resource Server providing requested data to Portal.

![image](uploads/1be927b02c823e642e8d3962696c552b/image.png)


In a simpler scenario FC can be deployed with standalone Keycloak instance and demo-portal Web application provided as part of Catalogue delivery for demonstration purpose. All deployment manifests are located in [`/deployment`](https://gitlab.eclipse.org/eclipse/xfsc/cat/fc-service/-/tree/main/deployment) folder, they can be used to deploy FC components manually or with Helm tool.

To deploy all services locally, we provide [a docker-compose script and further instructions](https://gitlab.eclipse.org/eclipse/xfsc/cat/fc-service/-/tree/main/docker).

FC consist of one or more FC Server instances and Store layer: Metadata Store (PostgreSQL), GraphDB Store (Neo4j) and Content Store (FileSystem). The Store layer components must be deployed first, then the FC Server component. Number of FC instances can be specified with `replicas` parameter in `fc-deployment.yaml` manifest or can be set dynamically scaling FC deployment. 

### FC configuration parameters

| Property                                              | Description                                      | Default value                     |
|-------------------------------------------------------|:--------------------------------------------------|:----------------------------------|
| server.port                                           | Port to access FC application on Web server (Tomcat)  | 8081       |
|  |  |  |
| spring.datasource.url      | JDBC url to Metadata Store (PostreSQL) | jdbc:postgresql://localhost:5432/postgres |
| spring.datasource.username | PostreSQL DB username                  | postgres   |
| spring.datasource.password | PostreSQL DB password (must be overwritten with k8s secret)          | _postgres_  |
| spring.transaction.default-timeout | Default timeout on read/write operations with Metadata Store | 10 sec      |
| spring.security.oauth2.resourceserver.jwt.issuer-uri  | Url to corresponding IAM realm | http://key-server:8080/realms/gaia-x |
|  |  |  |
| federated-catalogue.file-store.cached                 | To use caching FileStore implementation or not    | true       |
| federated-catalogue.file-store.cache-size             | Size of the FileStore cache, if it is enabled    | 128        |
| federated-catalogue.file-store.schema.location        | Path to relative FileStore Schema content location | schemaFiles    |
| federated-catalogue.file-store.context-cache.location | Path to relative FileStore Context Cache location | contextCacheFiles | 
| federated-catalogue.query.partners                    | List of other FC instances to be used in `distributed query` scenario | |
| federated-catalogue.query.self                        | This FC instance address | http://localhost:${server.port} |
| federated-catalogue.verification.participant.type     | GAIA-X Participant RDF type declaration           | "https://w3id.org/gaia-x/core#Participant" |
| federated-catalogue.verification.resource.type        | GAIA-X Resource RDF type declaration             | "https://w3id.org/gaia-x/core#Resource" |
| federated-catalogue.verification.service-offering.type| GAIA-X Service Offering RDF type declaration      | "https://w3id.org/gaia-x/core#ServiceOffering" |
| federated-catalogue.verification.semantics            | Switches semantics verification on/off | true |
| federated-catalogue.verification.schema.              | Switches schema verification on/off    | true |
| federated-catalogue.verification.vp-signature         | Switches VP signature verification on/off | true |
| federated-catalogue.verification.vc-signature         | Switches VC signature verification on/off | true |
| federated-catalogue.verification.signature-verifier   | Selects signature verification implementation (possible values are `local`, `uni-res`) | local |
| federated-catalogue.verification.did.base-url         | Universal Resolver base url | https://dev.uniresolver.io/1.0 |
| federated-catalogue.verification.did.cache.size       | Cache size for documents resolved with Universal Resolver | 100 |
| federated-catalogue.verification.did.cache.timeout    | TTL for cached documents resolved with Universal Resolver | 1H - one hour |
| federated-catalogue.verification.doc-loader.additional-contexts | Additional contexts to be preloaded for SD processing |  |
| federated-catalogue.verification.doc-loader.cache-size | Context documents cache size | 500  |
| federated-catalogue.verification.doc-loader.cache-timeout | TTL for cached context documents | 24H  |
| federated-catalogue.verification.doc-loader.enable-file   | Enable referencing context documents with `file:` scheme | true  |
| federated-catalogue.verification.doc-loader.enable-http   | Enable referencing context documents with `http/https:` scheme | true  |
| federated-catalogue.verification.doc-loader.enable-local-cachhe  | Enable local context documents cache | false  |
|  |  |  |
| datastore.file-path                                   | Path to the base FileStore location                   | target |
|  |  |  |
| graphstore.uri               | Bolt url to GraphDB Store (Neo4j) | bolt://localhost:7687 |
| graphstore.user              | Neo4j DB username                 | neo4j                 |
| graphstore.password          | Neo4j DB password (must be overwritten with k8s secret) | _12345_    |
|  |  |  |
| publisher.impl               | Publisher implementation to be used to publish SD events. Possible values:  `none` - publishing disabled, `ces` - SD events are published to Credentials Event Service, `nats` - SD events are published to other FC deployments via NATS message broker | none |
| publisher.url                | Url where publisher will send SD events, depends on the publisher implementation | nats://localhost:4222 if impl = `nats`, https://ces-v1.lab.gaia-x.eu if impl = `ces` |
| publisher.subject            | NATS subject where to publish SD events if publisher.impl = `nats`| fc.sd |
| publisher.instance           | The name of this FC deployment | http://localhost:8081 |
| publisher.send-content       | Will `nats` publisher send SD content or not | false |
| publisher.comp-url           | Address of the Compliance service to be used with `ces` publisher | https://compliance.lab.gaia-x.eu/v1/api |
|  |  |  |
| subscriber.impl              | Subscriber implementation to be used to subscribe for SD events. Possible values: `none` - subscription disabled, `ces` - FC load SD events from Credentials Event SErvice, `nats` - FC listens for SD events from NATS message broker | none |
| subscriber.url               | Url of the service where subscriber will listen/fetch for SD events, depends on the subscriber implementation | nats://localhost:4222 if impl = `nats`, https://ces-v1.lab.gaia-x.eu if impl = `ces` |
| subscriber.subject           | NATS subject to listen for SD events if subscriber.impl = `nats` | fc.sd.* |
| subscriber.instance          | The name of this FC deployment | http://localhost:8082 |
| subscriber.stream            | NATS stream to be used if subscriber.impl = `nats` | fc-sd |
| subscriber.queue             | NATS queue to listen for SD events | sd-processor |
| subscriber.group             | NATS group to be used | sd-group |
| subscriber.page-size         | The number of events to load in one request if subscriber.impl = `ces` | 20 |
| subscriber.fixed-rate        | The delay between requests to external CES instance | 30s |
| subscriber.verify.semantics  | Require semantic verification when processing CES events | true |
| subscriber.verify.schema     | Require schema verification when processing CES events | true |
| subscriber.verify.vp-signature | Require VP signature verification when processing CES events | false |
| subscriber.verify.vc-signature | Require VC signature verification when processing CES events | false |
| subscriber.verify.integrity. | Require content integrity verification when processing CES events | true |
|  |  |  |
| scheduler.sd.cron.expression | Schedule for SD expiration invalidation | 0 1 0 * * *
|  |  |  |
| keycloak.auth-server-url     | Keycloak root url                                       | http://key-server:8080  |
| keycloak.realm               | Keycloak realm storing authentication & authorization settings | gaia-x           |
| keycloak.resource            | Client configured in Keycloak to authenticate end users | federated-catalogue     |
| keycloak.credentials.secret  | Client's secret (must be overwritten with k83 secret)   | _password_              |

Any Catalogue property can be overwritten with environment variable in uppercase form: `datastore.file-path -> DATASTORE_FILE_PATH`, where all separators (dots, hyphens) are substituted with underscores.

Any other Spring Boot setting can be also set via profile property and overwritten with environment variable. 

### Logging Settings

The application use `Slf4j` logging framework with `logback` implementation. Root logging level set to `INFO`, increased logging level set to the following loggers: 
| Logger                       | Description                         | Level                     |
|------------------------------|:------------------------------------|:--------------------------|
| eu.gaiax.difs.fc             | Catalogue application logger        | DEBUG                     |
| org.springframework.web      | Spring MVC logger                   | DEBUG                     |
| org.springframework.security | Spring Security logger              | DEBUG                     |

As with any other settings, any logger can be customized with environment variables:
```
            - name: LOGGING_LEVEL_ORG_SPRINGFRAMEWORK_SECURITY
              value: INFO
```

### Monitoring and Metrics collection

The Service can be managed and monitored via [Spring Actuator endpoints](https://docs.spring.io/spring-boot/docs/current/actuator-api/htmlsingle/). Exposed [Actuator endpoints](http://fc-server.gxfs.dev/actuator) are `/health`, `/info`, `/metrics`, `/prometheus`. To collect application performance metrics with Prometheus the `/prometheus` endpoint should be used.  

