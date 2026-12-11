# Fuzzing wide and deep
*Fuzzing wide* is the act of sending an input across all of an API's unique requests in an attempt to discover a vulnerability. *Fuzzing deep* is the act of thoroughly testing an individual request with a variety of inputs, replacing headers, parameters, Query-strings, endpoints, path and the body of the request with the your payloads.

Wide and deep fuzzing can help you to adequately evaluate every feature of larger API's .
**Fuzzing wide** is used to test for issues across unique requests. Typically you can fuzz wide to test for improper assets management , finding all valid request methods, token handling issues and other info disclosure bugs.

**Fuzzing deep** is best used for testing many aspects of an individual requests. Most other bugs discovery will be found by fuzzing deep