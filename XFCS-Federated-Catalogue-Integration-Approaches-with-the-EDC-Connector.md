# XFSC Federated Catalogue ↔ EDC Connector — Integration Approaches

The phrase *"integrate the Federated Catalogue with the EDC Connector"* covers several genuinely different scenarios.
Two integrations that share the slogan can disagree on which side issues participant credentials, where
Self-Descriptions/Assets/Credentials are stored, and how dataspace contracts map onto FC asset records. This page is a
starting point for
that discussion — not a verdict.

## Questions to settle before picking an integration shape

The most productive first conversation is about *which* of these questions matter for your use case. The right shape
falls out of the answers.

1. **Where does the Self-Description live?** Inside the FC, inside the EDC's data offering catalogue, or replicated into
   both?
2. **Who issues participant and service credentials?** The federation's notary / GXDCH, the EDC's identity provider, or
   both with cross-recognition?
3. **How is trust verified at consumption time?** Does the consumer check trust against the FC, against the EDC's own
   contract framework, or both?
4. **How are dataspace contracts mapped to FC assets?** Is an EDC `ContractDefinition` a first-class FC asset, or does
   the FC only hold the offering that backs it?
5. **What is the trigger for catalogue synchronisation?** Push (EDC notifies FC on contract publication), pull (FC polls
   EDC catalogues), or out-of-band (operator-driven)?
6. **Which side owns the query surface for end users?** The EDC's federated catalogue API, the FC's REST + graph query,
   or a portal layered on top of both?

Different answers point at very different integration patterns — coexistence, replication, federation, or bridge — each
with its own operational cost.

## Proposing a new integration approach

If you are working on a new approach that should be tracked here, please open an issue on
the [federated-catalogue repository](https://github.com/eclipse-xfsc/federated-catalogue/issues) describing:

- The use case (who consumes what, across which trust boundary).
- Your answers to the six questions above.
- A sketch of the data flow and the trust chain.

Concrete proposals are easier to assess than abstract ones.
