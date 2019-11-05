
## What is CORS?

CORS stands for Cross-Origin Resource Sharing. The _same origin policy_ has been around for many years as a attempt to prevent potentially malicious web applications from accessing unauthorized resources. Under this policy, web applications in browsers are only allowed certain access to resources only if they are located at the same origin from which the application was served. This policy is enforced during the execution of `XMLHttpRequest` or the `Fetch` API in JavaScript.

There are, however, valid use cases to access resources across domains (origins) that need a special protocol that enforces some commonly accepted rules. All major Web browsers provide support for CORS.

## Why add support for CORS in Helidon?

Many modern Web applications need to access resources provided by a Helidon application even if the application itself is not served from a different domain. Although it is possible for any Helidon application to implement its own support for CORS, there are common tasks (such as processing preflight requests) that can be provided in a Helidon module. 

## The CrossOrigin annotation

## How can CORS be implemented in MP

## Configuring CORS

## Conclusions

## References

* https://en.wikipedia.org/wiki/Same-origin_policy
* https://www.w3.org/TR/cors/
