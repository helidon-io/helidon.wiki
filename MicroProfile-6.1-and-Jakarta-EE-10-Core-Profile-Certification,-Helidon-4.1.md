# Helidon 4.1 Compatibility Certification Summary

[MicroProfile 6.1 Compatibility Certification Request, Helidon 4.1](https://github.com/eclipse/microprofile/issues/467)

[Jakarta EE 10, Core Profile Compatibility Certification Request, Helidon 4.1](https://github.com/jakartaee/platform/issues/936)

Submitted 2024-08-2024

- [x] Organization Name ("Organization") and, if applicable, URL:<br/>
  [Oracle Corporation](https://oracle.com)
- [x] Product Name, Version and download URL (if applicable):<br/>
  [Helidon 4.1](https://helidon.io/docs/v4/about/introduction)
- [x] Specification Name, Version and download URL:<br/>
   [MicroProfile 6.1](https://download.eclipse.org/microprofile/microprofile-6.1/microprofile-spec-6.1.html)

   [Jakarta EE 10 Core Profile](https://jakarta.ee/specifications/coreprofile/10/jakarta-coreprofile-spec-10.0)
- [x] (Optional) TCK Version, digital SHA-256 fingerprint and download URL:<br/>
  See results below for specifics
- [x] Public URL of TCK Results Summary:<br/>
  <link to this file web page>
- [x] Any Additional Specification Certification Requirements:<br/>
    n/a
- [x] Java runtime used to run the implementation:<br/>
    Oracle Java 21
- [x] Summary of the information for the certification environment, operating system, cloud, ...:<br/>
	[INFO] os.detected.name: linux<br/>
	[INFO] os.detected.arch: x86_64<br/>
	[INFO] os.detected.version: Linux 5.15,  Ubuntu 20.04

- [x] By checking this box I acknowledge that the Organization I represent accepts the terms of the [EFTL](https://www.eclipse.org/legal/tck.php).
- [x] By checking this box I attest that all TCK requirements have been met, including any compatibility rules.

---
## MicroProfile 6.1

[Microprofile 6.1 Release](https://github.com/eclipse/microprofile/releases/tag/6.1)

[microprofile-config-tck 3.1](https://repo.maven.apache.org/maven2/org/eclipse/microprofile/config/microprofile-config-tck/3.1/microprofile-config-tck-3.1.jar): Tests run: 373, Failures: 0, Errors: 0, Skipped: 0

[microprofile-fault-tolerance-tck 4.0.2](https://repo.maven.apache.org/maven2/org/eclipse/microprofile/fault-tolerance/microprofile-fault-tolerance-tck/4.0.2/microprofile-fault-tolerance-tck-4.0.2.jar): Tests run: 442, Failures: 0, Errors: 0, Skipped: 0

[microprofile-health-tck 4.0.1](https://repo.maven.apache.org/maven2/org/eclipse/microprofile/health/microprofile-health-tck/4.0.1/microprofile-health-tck-4.0.1.jar): Tests run: 28, Failures: 0, Errors: 0, Skipped: 0

[microprofile-jwt-auth-tck 2.1](https://repo.maven.apache.org/maven2/org/eclipse/microprofile/jwt/microprofile-jwt-auth-tck/2.1/microprofile-jwt-auth-tck-2.1.jar): Tests run: 199, Failures: 0, Errors: 0, Skipped: 0

[microprofile-metrics-api-tck 5.1.1](https://repo.maven.apache.org/maven2/org/eclipse/microprofile/metrics/microprofile-metrics-api-tck/5.1.1/microprofile-metrics-api-tck-5.1.1.jar): Tests run: 188, Failures: 0, Errors: 0, Skipped: 0

[microprofile-openapi-tck 3.1.1](https://repo1.maven.org/maven2/org/eclipse/microprofile/openapi/microprofile-openapi-tck/3.1.1/microprofile-openapi-tck-3.1.1.jar): Tests run: 291, Failures: 0, Errors: 0, Skipped: 0

[microprofile-opentracing-tck 3.0](https://repo.maven.apache.org/maven2/org/eclipse/microprofile/opentracing/microprofile-opentracing-tck/3.0/microprofile-opentracing-tck-3.0.jar): Tests run: 66, Failures: 0, Errors: 0, Skipped: 0

[microprofile-rest-client-tck 3.0.1](https://repo.maven.apache.org/maven2/org/eclipse/microprofile/rest/client/microprofile-rest-client-tck/3.0.1/microprofile-rest-client-tck-3.0.1.jar): Tests run: 216, Failures: 0, Errors: 0, Skipped: 19

[microprofile-telemetry-tck 1.1](https://repo.maven.apache.org/maven2/org/eclipse/microprofile/telemetry/tracing/microprofile-telemetry-tracing-tck/1.1/microprofile-telemetry-tracing-tck-1.1.jar): Tests run: 55, Failures: 0, Errors: 0, Skipped: 0

## MicroProfile Stand-alone features

[microprofile-graphql-tck 2.0](https://repo.maven.apache.org/maven2/org/eclipse/microprofile/graphql/microprofile-graphql-tck/2.0/microprofile-graphql-tck-2.0.jar): Tests run: 236, Failures: 0, Errors: 0, Skipped: 0

[microprofile-reactive-messaging-tck 3.0](https://repo.maven.apache.org/maven2/org/eclipse/microprofile/reactive/messaging/microprofile-reactive-messaging-tck/3.0/microprofile-reactive-messaging-tck-3.0.jar): Tests run: 77, Failures: 0, Errors: 0, Skipped: 0

[microprofile-reactive-streams-operators-tck 3.0](https://repo.maven.apache.org/maven2/org/eclipse/microprofile/reactive-streams-operators/microprofile-reactive-streams-operators-tck/3.0/microprofile-reactive-streams-operators-tck-3.0.jar): Tests run: 1949, Failures: 0, Errors: 0, Skipped: 678

[microprofile-lra-tck 2.0](https://repo.maven.apache.org/maven2/org/eclipse/microprofile/lra/microprofile-lra-tck/2.0/microprofile-lra-tck-2.0.jar): Tests run: 133, Failures: 0, Errors: 0, Skipped: 0

## Jakarta EE 10 Core Profile

[jakarta-annotations-tck 2.1.1](https://download.eclipse.org/jakartaee/annotations/2.1/jakarta-annotations-tck-2.1.1.zip): 

SHA-256: `8c2131d51c75cde4be74382f662519f9fd439f4ce4dd60832ed55b796e5f72f3`

Tests run: 1, Failures: 0, Errors: 0, Skipped: 0

CDI Tests are extracted from [CDI TCK 4.0.13 Distribution](https://download.eclipse.org/jakartaee/cdi/4.0/cdi-tck-4.0.13-dist.zip)

SHA-256: `566c547e1a9c66792eefcc6feafea87ab0c0f2e3f71385bf96865359a685df00`

[jakarta-cdi-tck 4.0.13](https://repo1.maven.org/maven2/jakarta/enterprise/cdi-tck-api/4.0.13/cdi-tck-api-4.0.13.jar): 

Tests run: 712, Failures: 0, Errors: 0, Skipped: 0

[jakarta-cdi-lang-model-tck 4.0.13](https://repo1.maven.org/maven2/jakarta/enterprise/cdi-tck-lang-model/4.0.13/cdi-tck-lang-model-4.0.13.jar): 

Tests run: 1, Failures: 0, Errors: 0, Skipped: 0

[jakarta-core-profile-tck 10.0.3](https://www.eclipse.org/downloads/download.php?file=/ee4j/jakartaee-tck/jakartaee10/staged/eftl/jakarta-core-profile-tck-10.0.3.zip): 

SHA-256: `a531a6ffc1eedfced6383a519013d176060b8280189141dcd626c26aad8502ac`

Tests run: 13, Failures: 0, Errors: 0, Skipped: 0

[jakarta.inject-tck 2.0.2](https://download.eclipse.org/jakartaee/dependency-injection/2.0/jakarta.inject-tck-2.0.2-bin.zip): 

SHA-256: `23bce4317ca061c3de648566cdf65c74b57e1264d6891f366567955d6b834972`

Tests run: 50, Failures: 0, Errors: 0

[jakarta-jsonb-tck 3.0.0](https://www.eclipse.org/downloads/download.php?file=/ee4j/jakartaee-tck/jakartaee10/promoted/eftl/jakarta-jsonb-tck-3.0.0.zip): 

SHA-256: `954fd9a3a67059ddeabe5f51462a6a3b542c94fc798094dd8c312a6a28ef2d0b`

Tests run: 295, Failures: 0, Errors: 0, Skipped: 5

JSON P Test TCKs are extracted from [Jakarta JSON P TCK 2.1.1](https://download.eclipse.org/jakartaee/jsonp/2.1/jakarta-jsonp-tck-2.1.1.zip)

SHA-256: `949f203de84deffa8c7892b555918e42f1dd220ccb7b6800741ea58af62737c1`

[jakarta-jsonp-tck 2.1.1](https://repo1.maven.org/maven2/jakarta/json/jakarta.json-tck-tests/2.1.1/jakarta.json-tck-tests-2.1.1.jar): 

Tests run: 179, Failures: 0, Errors: 0, Skipped: 0

[jakarta-jsonp-pluggability-tck 2.1.1](https://repo1.maven.org/maven2/jakarta/json/jakarta.json-tck-tests-pluggability/2.1.1/jakarta.json-tck-tests-pluggability-2.1.1.jar): 

Tests run: 18, Failures: 0, Errors: 0, Skipped: 0

[jakarta-restful-ws-tck 3.1.5](https://www.eclipse.org/downloads/download.php?file=/ee4j/jakartaee-tck/jakartaee10/staged/eftl/jakarta-restful-ws-tck-3.1.5.zip): 

SHA-256: `93bf5bd22a217fd1950026feaeec6a234c7a67137657d64a13bb56b105b0fb2e`

Tests run: 2647, Failures: 0, Errors: 0, Skipped: 132