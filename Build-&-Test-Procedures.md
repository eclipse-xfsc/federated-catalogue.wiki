Ensure you have JDK 11, Maven 3.5.4 (or newer) and Git installed. _Note: FC use Neo4j Java Driver v4.4.x, which requires Java v11, it is not compatible with higher Java versions._

First clone the FC repository:

```
>git clone https://gitlab.com/gaia-x/data-infrastructure-federation-services/cat/fc-service.git
```

Then go to the project root folder and build it with maven:

```
>mvn clean install
```

This will build all FC modules and run FC test suite.

To run service components locally go to /docker folder and start all of them with docker-compose:

```
>cd docker
>docker-compose up
```
This command will start the following containers:
- postgres: PostgreSQL DB to store Catalogue metadata
- neo4j: Neo4J Graph DB to store Catalogue Self-Descriptions RDF triples
- keycloak: IAM platform protecting Catalogue, provides Authentication & Authorization facilities
- fc-server: the Federated Catalogue application
- demo-portal: demo/test Web application providing UI for the Catalogue

For details about `keycloak` settings please read this [README](https://gitlab.eclipse.org/eclipse/xfsc/cat/fc-service/-/tree/main/docker#keycloak-setup)

Then go to the demo-portal application in your browser using `http://localhost:8088` address. It'll present home screen where we can login via keycloak and then explore FC functionality. Default administration credentials to access FC are `admin/admin`.
