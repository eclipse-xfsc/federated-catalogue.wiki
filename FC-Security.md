> **Authoritative source**: security architecture is covered in the arc42 document at
> `github.com/eclipse-xfsc/docs/federated-catalogue/src/docs/architecture/`.
> This page is a short orientation.

The Federated Catalogue is protected as an **OAuth2 Resource Server** in front of a Keycloak realm (default realm
`gaia-x`, client `federated-catalogue`). Access tokens are JWTs validated against the Keycloak `issuer-uri`.
Authorization is role-based; roles such as `Ro-MU-CA` and `ADMIN_ALL` are provisioned in Keycloak and consumed by the FC
and the demo portal.

(Verifiable) Credential trust is layered on top of HTTP-level auth via a **trust-framework chain**:

1. **Signature verification** of the Verifiable Presentation and its enclosed Verifiable Credentials (configurable; can
   be delegated to a Universal Resolver or run locally).
2. **Trust-anchor validation** against the framework's anchor list (e.g. the Gaia-X Digital Clearing House when the
   `gaia-x` framework is enabled).
3. **Semantics validation** against the framework's RDF ontology (default: Loire 2511 for Gaia-X).
4. **Schema (SHACL) validation** when enabled.

Each step is independently togglable via `federated-catalogue.verification.*` properties; see
the [Installation & Configuration Guide](Installation-&-Configuration-Guide).

![SSI_Login_-_Full](uploads/f91116057def73ca95e37f9dbfea6cc2/SSI_Login_-_Full.png)

For details refer to the arc42 chapters and ADRs.
