> **Note: Historical Baseline**
> The performance data below was captured on a Neo4j-only graph store running Java 11 using Gatling, prior to the XFSC
> era. The current federated-catalogue runs Spring Boot 3.5.7 on Java 21 with Fuseki as the default graph store. These
> results are retained as a historical reference and have not been re-baselined against the current stack.

We have the following performance requirements

| Acceptance criteria | Resolution/Status |
| ------ | ------ |
| All operations that are accessible from the public API can scale to at least 100 requests per second       | One FC instance handles up to 90 SD operations and over 400 query operations per second. Four FC instances handle more than 300 SD operations per second |
|Catalogue must handle 100 read transaction of Self-Description per second | One FC instance can handle more, as the read/search operations are fastest in SD manipulation scenario |
|Catalogue must handle 50 update transactions of Self-Description per second | One FC instance handles up to 90 SD mixed operations (update + get/search) per second | 
|Catalogue must handle 20 query transactions over the Self-Description Graph per second | One FC instance handles over 400 query operations per second |
|Self-Description Graph must handle the creation, update, and deletion of a single SD in less than 2 seconds | On the small number of concurrent users FC handles all 5 SD operations in less then 1 second |
|The indexed graph must be capable of handling at least one million defined nodes, ten million properties, and ten million annotations at nodes or properties.        | Not tested yet |

To support the requirements above we prepared two test scenarios: 
- Self-Description Management - contains 5 steps with SD operations (Add SD, Get SD by hash, Search SD by field, Revoke SD, Delete SD)
- Graph Query - contains one step with several queries in OpenCypher executed against Neo4J DB

Performance tests were developed and executed with Gatling. Test results are: [perf_results.xlsx](uploads/0bc666faefdc09a1b8a12e9c3d8d2186/perf_results.xlsx)

The graphs presenting dependence of throughput and latency vs the number of concurrent users for these two scenarios are:

![Screenshot_2023-02-06_at_18.19.09](uploads/81261c87808d1fb351ff9fc3fbb77109/Screenshot_2023-02-06_at_18.19.09.png)

Query tests were executed on one FC instance with more than 20000 active SDs registered.

Scalability tests were done with one, two and four FC instances on SD management scenario. We see expected improvement in throughput and latency when number of instances increases.

The slowest operation from SD manipulation steps is SD addition, especially its SD verification part. We'll investigate how it can be improved.   