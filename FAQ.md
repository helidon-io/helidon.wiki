1. **What is Helidon?**
   
   Helidon is a set of Java libraries for writing microservices.
   Helidon comes in two flavors: Helidon SE and Helidon MP.
   It's open source and available under Apache 2.0.

1. **What's the difference between Helidon SE and MP?**

   The difference is primarily programming style. 

   Helidon MP is our implementation of [MicroProfile](https://microprofile.io).
   MicroProfile has its roots in Java EE, so you will see familiar APIs
   like JAX-RS, CDI and JSON-P. MicroProfile also defines new APIs like
   MicroProfile health and metrics. Since MicroProfile grew out of Java EE the APIs
   tend to follow a declarative style that is heavy in use of annotations.

   Helidon SE is our own API. It uses a functional style of
   programming with little use of annotations. You're just calling 
   methods on pojos. No magic!

1. **What version of MicroProfile do you support?**

   Helidon 1.0.0 supports MicroProfile 1.2 with
   updated component versions. Specifically:

   * CDI 2.0
   * JAX-RS 2.1
   * JSONP 1.1.2
   * MicroProfile Config 1.2.1
   * MicroProfile Health 1.0
   * MicroProfile JWT 1.1.1
   * MicroProfile Metrics 1.1
   * MicroProfile Fault Tolerance 1.1.3
   
1. **What versions of Java SE do you support?**

   Java SE 8 and 11.
   
1. **Do you ship Java Platform Module System (JPMS) modules?**

   Helidon jar files are JPMS modules that contain Java SE 8 byte codes. So you
   can use them either as JPMS modules or vanilla jars.
   
1. **How do I get started with Helidon?**

   Head on over to [https://helidon.io](helidon.io) and click Getting Started.

1. **Can I use injection in Helidon SE?**

   If you want to develop using injection then we recommend you use Helidon MP.

1. **Do you have an HTTP Client?**

   Currently there is no Helidon specific HTTP Client. For Helidon MP we are
   working on a MicroProfile HTTP Client implementation. Until that's ready
   you can consider using the JAX-RS HTTP Client.

   For Helidon SE we recommend you take a look at the new
   [HTTP Client](https://docs.oracle.com/en/java/javase/11/docs/api/java.net.http/java/net/http/HttpClient.html)
   in Java 11. But, of course, you can use other clients if you wish.

1. **Do you have database integration?**

   For Helidon MP take a look at our
   [Hikari Connection Pool](https://github.com/oracle/helidon/tree/master/integrations/cdi/datasource-hikaricp)
   CDI extension. This lets you configure and inject a `DataSource`. We also
   have extensions for the
  [Oracle OCI Object Store](https://github.com/oracle/helidon/tree/master/integrations/cdi/oci-objectstorage-cdi) 
  and
  [Redis](https://github.com/oracle/helidon/tree/master/integrations/cdi/jedis-cdi).
   
   For Helidon SE, just use whatever persistence/database client libraries you
   wish.

1. **I see your examples use Maven. Do you support Gradle?**

   Of course we do! To see some example Gradle files take a look at our
   [SE](https://github.com/oracle/helidon/tree/master/examples/quickstarts/helidon-quickstart-se)
   and
   [MP](https://github.com/oracle/helidon/tree/master/examples/quickstarts/helidon-quickstart-mp)
   quickstarts.

1. **Sometimes on MacOS when I start a Helidon application it starts fine, but I can't connect to it. What's wrong?**

   This can happen if you're running local docker containers that are binding
   to the same port with IPv4. For details see issue 
   [#249](https://github.com/oracle/helidon/issues/249)
   
1. **Why did you change APIs in 0.11.0/1.0.0? My 0.10.5 application won't compile.**

   We had some inconsistencies and other issues with of our APIs. To fix this
   required breaking API compatibility. We chose to do this before our 1.0 release
   so that we can have better API stability after 1.0. We apologies for the 
   inconvenience.
   
   For a description of the changes please see [API Changes](https://github.com/oracle/helidon/wiki/API-Changes-in-1.0)
   
   