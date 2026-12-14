# Fuzzing Wide for Improper Assets Management
Improper assets management bugs arise when an organization exposes APIs that are either retired, in a test environment, or still in development. In any of these cases, there is a good chance  the API has fewer protections than its supported production counterparts. Improper assets management might affect a single endpoint or request. So its useful to fuzz wide to test if improper asset management  exists for any request across and API.

>**In order to fuzz wide for this problem, it helps to have a specification of the API or a collection file that will make the requests available in postman. This section assumes you have an API collection available**

As discussed in Chapter 3, you can find improper assets management vulnerabilities by paying close attention to outdated API documentation. If an organization’s API documentation has not been updated along with the organization’s API endpoints, it could contain references to portions of the API that are no longer supported. Also, check any sort of changelog or GitHub repository. A changelog that says something along the lines of "resolved broken  object level authorization vulnerability in `v3`" will make finding an endpoint still using `v1` or `v2` sweeter.

Other than using documentation, you can discover improper assets vulnerabilities through the use of fuzzing.One of the best ways to do this is to watch for patterns in the business logic and test your assumptions.

in Figure 9-8, you can see that the baseURL variable used within all
requests for this collection is https://petstore.swagger.io/v2. Try replacing `v2`
with `v1` and using Postman’s Collection Runner 

![[Pasted image 20261211100513.png]]

The production version of the sample API is `v2`, so it would be a good idea to test a few keywords, like `v1`, `v3`, `test`, `mobile`, `uat`, `dev`, and old, as well as any interesting paths discovered during analysis or reconnaissance testing. Additionally, some API providers will allow access to administrative functionality by adding /internal/ to the path before or after the versioning,
which would look like this:

```http
/api/v2/internal/users
/api/internal/v2/users
```

As discussed earlier in the section, begin by developing a baseline for how the API responds to typical requests using the Collection Runner with the API’s expected version path. Figure out how an API responds to a successful request and how it responds to bad ones (or requests for resources that do not exist).

To make our testing easier, we’ll set up the same test for status codes of 200 we used earlier in this chapter. If the API provider typically responds with status code 404 for nonexistent resources, a 200 response for those resources would likely indicate that the API is vulnerable. Make sure to insert this test at the collection level so that it will be run on every request when you use the Collection Runner.

Now save and run your collection. Inspect the results for any requests that pass this test. Once you’ve reviewed the results, rinse and repeat with a new keyword. If you discover an improper asset management vulnerability, your next step will be to test the non-production endpoint for additional weaknesses. This is where your information-gathering skills will be put to good use. On the target’s GitHub or in a changelog, you might discover that the older version of the API was vulnerable to a BOLA attack, so you could attempt such an attack on the vulnerable endpoint. If you don’t find any leads during reconnaissance, combine the other techniques found in this book to leverage the vulnerability.