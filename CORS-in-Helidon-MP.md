> :warning: `NOTE` This wiki is somewhat obsolete. It was a working document when we first started thinking about CORS support. Please see the doc and the code of authoritative information.

----


## What is CORS?

CORS stands for Cross-Origin Resource Sharing. The _same origin policy_ has been around for many years as an attempt to control access to resources located at different domains. Under this policy, Web applications running in browsers are allowed access to resources _only if_ they are located at the same origin from which the application was served. This policy is enforced during the execution of `XMLHttpRequest` or the `Fetch` API in JavaScript.

There are, however, valid use cases to access resources across domains that need a special protocol that enforces some commonly accepted rules. All major Web browsers provide support for CORS today.

CORS distinguishes between two type of requests: simple and not simple. Roughly speaking, a simple request is a `GET`, a `HEAD` or a form `POST`; anything else (such as a `PUT` with a JSON payload) is regarded as not simple. All simple requests can be submitted directly (with the correct headers) while all others require a so-called preflight request, whereby the browser requests permission using the `OPTIONS` method before submitting the actual request. If a server does not approve the preflight request, the final request is never submitted. 

## Why add support for CORS in Helidon?

Many modern Web applications need to access resources provided by a Helidon service even if the application itself is not served from the same domain. Although it is possible for any Helidon application to implement its own support for CORS, there are common tasks (such as processing preflight requests) that can be provided in a Helidon module. 

Application developers can configure access to these resources via configuration or via metadata stored in annotations. Annotations are self-contained and co-located with the resource handlers themselves, while external configuration is more useful when multiple resources are to be configured at once.

## The CrossOrigin annotation

Using the `@CrossOrigin` annotation is one way for developers to configure CORS in MP. It is the preferred way of configuration if only certain resources participate in CORS. The following is an example of this annotation:

```
@CrossOrigin(value = {"http://foo.bar", "http://bar.foo"},
             allowHeaders = {"X-foo", "X-bar"},
             allowMethods = {HttpMethod.DELETE, HttpMethod.PUT})
```

This annotation states that the resource associated with it (more on this later) shall accept access from the origins `http://foo.bar` and `http://bar.foo` using `DELETE` or `PUT` and that requests can include the non-standard headers `X-foo` and `X-bar`.

Given that the `CrossOrigin` annotation lists allowed HTTP methods, it seems inappropriate to associate it with a single JAX-RS resource method for, say, either `DELETE` or `PUT` in this example --note that a JAX-RS resource method cannot be annotated with more than one HTTP method. Moving the annotation to the resource class itself helps as longs as there are no subresources in the class that require a different configuration. An alternative, which also connects to how the CORS protocol actually works, is for developers to provide a resource for `OPTIONS` and place the `CrossOrigin` annotation there. For example,

```
@RequestScoped
@Path("/cors2")
static public class CorsResource2 {

    @OPTIONS
    @CrossOrigin(value = {"http://foo.bar", "http://bar.foo"},
                 allowHeaders = {"X-foo", "X-bar"},
                 allowMethods = {HttpMethod.DELETE, HttpMethod.PUT})
    public void options() {
    }

    @DELETE
    public void deleteCors() {
        // delete logic here
    }

    @PUT
    public void putCors() {
        // put logic here
    }
}
```

Preflight requests in CORS use `OPTIONS` as the means to confirm access before executing the final request. Overriding the `OPTIONS` method above has another benefit: by default JAX-RS implementations are required to provide a _default_ `OPTIONS` method if one is not defined, and whose definition is incompatible with the CORS protocol. By having developers override this method as part of CORS, we also ensure that those default implementations are not triggered.

> _Considering that a list of methods is typically part of the annotation's metadata, is there a better location for `CrossOrigin`?_

## How can CORS be implemented in MP?

In order to validate actual requests and process preflight requests, Helidon needs a container filter that inspects headers and makes decisions. There are 3 types of requests:

1. Normal: these are not related to CORS and are simply passed to the next filter in the chain. All CORS requests must include an `Origin` header.
2. Actual: an actual CORS request that is simple or has already been "preflown". 
3. Preflight: a CORS request with `OPTIONS` used by a user agent to check access before the actual request is submitted.

For more information see the implementation in [iii].

## Configuring CORS

When a large number of application resources require CORS configuration, it is more convenient for developers to provide this metadata in config. For example,

```
cors:
    - path-prefix: /cors1
      allow-origins: ["*"]
      allow-methods: ["*"]
    - path-prefix: /cors2
      allow-origins: ["http://foo.bar", "http://bar.foo"]
      allow-methods: ["DELETE", "PUT"]
```

The config snippet above has entries for two _path prefixes_, namely `/cors1` and `/cors2`. Any request whose URI matches the prefix `/cors1` would allow all origins and all methods, while any request whose URI matches `/cors2` would allow only a restricted list of origins and methods. 

Alternatively, this configuration can be provided as properties in `microprofile-config.properties` as follows:

```
cors.0.path-prefix=/cors1
cors.0.allow-origins=*
cors.0.allow-methods=*
cors.1.path-prefix=/cors2
cors.1.allow-origins=http://foo.bar, http://bar.foo
cors.1.allow-methods=DELETE, PUT
```

> _One problem with this approach is that, if multiple applications are supported and they share a path such as `/cors1` or `/cors2`, this configuration will apply to all of them. One possibility is to include application paths in the configuration, e.g. in this case require `/app/cors1` and `/app/cors2` instead._

## Helidon SE

It should be possible to add support for CORS in Helidon SE using a configuration similar to the one in the previous section and either explicitly or implicitly placing a `CorsSupport` service in the SE pipeline. 

## Helidon MP Implementation

A Helidon MP implementation of the design described in this document is available here:

https://github.com/spericas/helidon/blob/cors/microprofile/cors/

## References

[i] https://en.wikipedia.org/wiki/Same-origin_policy

[ii] https://www.w3.org/TR/cors/

[iii] https://github.com/spericas/helidon/blob/cors/microprofile/cors/src/main/java/io/helidon/microprofile/cors/CrossOriginFilter.java 
