1. **What is Helidon?**
   
   Helidon is a set of Java libraries for writing microservices.
   Helidon comes in two flavors: Helidon SE and Helidon MP.
   It's open source and available under Apache 2.0.

1. **What's the difference between Helidon SE and MP?**

   The difference is primarily programming style. 

   Helidon MP is our implementation of [Eclipse MicroProfile](https://microprofile.io).
   MicroProfile has familiar enterprise Java APIs
   like JAX-RS, CDI and JSON-P. MicroProfile also defines new APIs like
   MicroProfile health and metrics. MicroProfile APIs
   tend to follow a declarative style that is heavy in use of annotations.

   Helidon SE is our own reactive API. It uses a functional style of
   programming with little use of annotations. You're just calling 
   methods on pojos. No magic!

1. **What version of MicroProfile do you support?**

   Helidon 2.X supports MicroProfile 3.3. For a full list of APIs see [Summary of Supported APIs](https://github.com/oracle/helidon/wiki/Supported-APIs)
   
1. **What versions of Java SE do you support?**

   Helidon 2.x requires Java SE 11 or newer.

   Helidon 1.x requires Java SE 8 or newer.
   
1. **Do you ship Java Platform Module System (JPMS) modules?**

   Yes
   
1. **How do I get started with Helidon?**

   Head on over to [https://helidon.io](helidon.io) and click Getting Started.

1. **Can I use injection in Helidon SE?**

   If you want to develop using injection then we recommend you use Helidon MP.

1. **Do you have an HTTP Client?**

   For Helidon MP we support the MicroProfile HTTP Client. 

   For Helidon SE 2.0 we have the [WebClient](https://helidon.io/docs/v2/#/se/webclient/01_introduction)

1. **Do you have database integration?**

   Yes.

   For Helidon MP take a look at our
   [Hikari Connection Pool](https://github.com/oracle/helidon/tree/master/integrations/cdi/datasource-hikaricp)
   CDI extension. This lets you configure and inject a `DataSource`. We also
   have extensions for the
  [Oracle OCI Object Store](https://github.com/oracle/helidon/tree/master/integrations/cdi/oci-objectstorage-cdi) 
  and
  [Redis](https://github.com/oracle/helidon/tree/master/integrations/cdi/jedis-cdi).
   
   For Helidon SE 2.0 we have the [DBClient](https://helidon.io/docs/v2/#/se/dbclient/01_introduction)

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
   


   
   