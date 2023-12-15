# Helidon 4.0 Compatibility Certification Summary
Submitted Dec. 07, 2023

- [x] Organization Name ("Organization") and, if applicable, URL:<br/>
  [Oracle Corporation](https://oracle.com)
- [x] Product Name, Version and download URL (if applicable):<br/>
  [Helidon 4.0](https://helidon.io/docs/4.0.1/index.html#/about/introduction)
- [x] Specification Name, Version and download URL:<br/>
   [MicroProfile 6.0](https://download.eclipse.org/microprofile/microprofile-6.0/microprofile-spec-6.0.html)
   [Jakarta EE 10 Core Profile](https://jakarta.ee/specifications/coreprofile/10/jakarta-coreprofile-spec-10.0)
- [x] (Optional) TCK Version, digital SHA-256 fingerprint and download URL:<br/>
  See results below for specifics
- [x] Public URL of TCK Results Summary:<br/>
  <link to this file web page>
- [x] Any Additional Specification Certification Requirements:<br/>
    n/a
- [x] Java runtime used to run the implementation:<br/>
    Oracle Java SDK 21+35-LTS-2513
- [x] Summary of the information for the certification environment, operating system, cloud, ...:<br/>
	[INFO] os.detected.name: linux<br/>
	[INFO] os.detected.arch: x86_64<br/>
	[INFO] os.detected.version: Linux Mint 21

- [x] By checking this box I acknowledge that the Organization I represent accepts the terms of the [EFTL](https://www.eclipse.org/legal/tck.php).
- [x] By checking this box I attest that all TCK requirements have been met, including any compatibility rules.

---
## MicroProfile 6.0

[Microprofile 6.0 Release](https://github.com/eclipse/microprofile/releases/tag/6.0)

[microprofile-config-tck 3.0.3](https://repo1.maven.org/maven2/org/eclipse/microprofile/config/microprofile-config-tck/3.0.3/microprofile-config-tck-3.0.3.jar): Tests run: 367, Failures: 0, Errors: 0, Skipped: 0

[microprofile-fault-tolerance-tck 4.0.2](https://repo1.maven.org/maven2/org/eclipse/microprofile/fault-tolerance/microprofile-fault-tolerance-tck/4.0.2/microprofile-fault-tolerance-tck-4.0.2.jar): Tests run: 442, Failures: 0, Errors: 0, Skipped: 0

[microprofile-health-tck 4.0.1](https://repo1.maven.org/maven2/org/eclipse/microprofile/health/microprofile-health-tck/4.0.1/microprofile-health-tck-4.0.1.jar): Tests run: 28, Failures: 0, Errors: 0, Skipped: 0

[microprofile-jwt-auth-tck 2.1](https://repo1.maven.org/maven2/org/eclipse/microprofile/jwt/microprofile-jwt-auth-tck/2.1/microprofile-jwt-auth-tck-2.1.jar): Tests run: 199, Failures: 0, Errors: 0, Skipped: 0

[microprofile-metrics-api-tck 5.0.1](https://repo1.maven.org/maven2/org/eclipse/microprofile/metrics/microprofile-metrics-api-tck/5.0.1/microprofile-metrics-api-tck-5.0.1.jar): Tests run: 148, Failures: 0, Errors: 0, Skipped: 0

[microprofile-openapi-tck 3.1.1](https://repo1.maven.org/maven2/org/eclipse/microprofile/openapi/microprofile-openapi-tck/3.1.1/microprofile-openapi-tck-3.1.1.jar): Tests run: 291, Failures: 0, Errors: 0, Skipped: 0

[microprofile-opentracing-tck 3.0](https://repo1.maven.org/maven2/org/eclipse/microprofile/opentracing/microprofile-opentracing-tck/3.0/microprofile-opentracing-tck-3.0.jar): Tests run: 66, Failures: 0, Errors: 0, Skipped: 0

[microprofile-rest-client-tck 3.0](https://repo1.maven.org/maven2/org/eclipse/microprofile/rest/client/microprofile-rest-client-tck/3.0/microprofile-rest-client-tck-3.0.jar): Tests run: 216, Failures: 0, Errors: 0, Skipped: 19

[microprofile-telemetry-tck 1.0](https://repo1.maven.org/maven2/org/eclipse/microprofile/telemetry/tracing/microprofile-telemetry-tracing-tck/1.0/microprofile-telemetry-tracing-tck-1.0.jar): Tests run: 12, Failures: 0, Errors: 0, Skipped: 0

## MicroProfile Stand-alone features

[microprofile-graphql-tck 2.0](https://repo1.maven.org/maven2/org/eclipse/microprofile/graphql/microprofile-graphql-tck/2.0/microprofile-graphql-tck-2.0.jar): Tests run: 236, Failures: 0, Errors: 0, Skipped: 0

[microprofile-reactive-messaging-tck 3.0](https://repo1.maven.org/maven2/org/eclipse/microprofile/reactive/messaging/microprofile-reactive-messaging-tck/3.0/microprofile-reactive-messaging-tck-3.0.jar): Tests run: 77, Failures: 0, Errors: 0, Skipped: 0

[microprofile-reactive-streams-operators-tck 3.0](https://repo1.maven.org/maven2/org/eclipse/microprofile/reactive-streams-operators/microprofile-reactive-streams-operators-tck/3.0-RC1/microprofile-reactive-streams-operators-tck-3.0.jar): Tests run: 1949, Failures: 0, Errors: 0, Skipped: 678

[microprofile-lra-tck 2.0](https://repo1.maven.org/maven2/org/eclipse/microprofile/lra/microprofile-lra-tck/2.0-RC1/microprofile-lra-tck-2.0.jar): Tests run: 133, Failures: 0, Errors: 0, Skipped: 0

## Jakarta EE 10 Core Profile

[jakarta-annotations-tck 2.1.1](https://download.eclipse.org/jakartaee/annotations/2.1/jakarta-annotations-tck-2.1.1.zip): Tests run: 1, Failures: 0, Errors: 0, Skipped: 0

[jakarta-cdi-tck 4.0.12](https://repo1.maven.org/maven2/jakarta/enterprise/cdi-tck-api/4.0.12/cdi-tck-api-4.0.12.jar): Tests run: 712, Failures: 0, Errors: 0, Skipped: 0

Excluded: org/jboss/cdi/tck/tests/definition/bean/types/ManagedBeanTypesTest.java

TCK-Challenge: https://github.com/jakartaee/cdi-tck/issues/485

[jakarta-cdi-lang-model-tck 4.0.12](https://repo1.maven.org/maven2/jakarta/enterprise/cdi-tck-lang-model/4.0.12/cdi-tck-lang-model-4.0.12.jar): Tests run: 1, Failures: 0, Errors: 0, Skipped: 0

[jakarta-core-profile-tck 10.0.2](https://www.eclipse.org/downloads/download.php?file=/ee4j/jakartaee-tck/jakartaee10/staged/eftl/jakarta-core-profile-tck-10.0.2.zip): Tests run: 13, Failures: 0, Errors: 0, Skipped: 0

[jakarta.inject-tck 2.0.2](https://download.eclipse.org/jakartaee/dependency-injection/2.0/jakarta.inject-tck-2.0.2-bin.zip): Tests run: 50, Failures: 0, Errors: 0

[jakarta-jsonb-tck 3.0.0](https://www.eclipse.org/downloads/download.php?file=/ee4j/jakartaee-tck/jakartaee10/promoted/eftl/jakarta-jsonb-tck-3.0.0.zip): Tests run: 295, Failures: 0, Errors: 0, Skipped: 5

[jakarta-jsonp-tck 2.1.1](https://repo1.maven.org/maven2/jakarta/json/jakarta.json-tck-tests/2.1.1/jakarta.json-tck-tests-2.1.1.jar): Tests run: 179, Failures: 0, Errors: 0, Skipped: 0

[jakarta-jsonp-pluggability-tck 2.1.1](https://repo1.maven.org/maven2/jakarta/json/jakarta.json-tck-tests-pluggability/2.1.1/jakarta.json-tck-tests-pluggability-2.1.1.jar): Tests run: 18, Failures: 0, Errors: 0, Skipped: 0

[jakarta-restful-ws-tck 3.1.4](https://www.eclipse.org/downloads/download.php?file=/ee4j/jakartaee-tck/jakartaee10/staged/eftl/jakarta-restful-ws-tck-3.1.4.zip): Tests run: 2575, Failures: 0, Errors: 0, Skipped: 128

Excluded: ee/jakarta/tck/ws/rs/jaxrs21/ee/sse/sseeventsource/JAXRSClientIT.java

Requires: https://github.com/eclipse-ee4j/jersey/pull/5490

Excluded: ee/jakarta/tck/ws/rs/ee/rs/container/responsecontext/JAXRSClientIT.java

TCK-Challenge: https://github.com/jakartaee/rest/issues/1199
