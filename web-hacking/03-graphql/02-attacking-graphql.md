# Attacking graphql
You can fuzz graphql path with ffuf

```bash
ffuf -w graphql.txt -u target/FUZZ
```

Or look using your HTTP proxy for POST requests with *mutations* and *query* fields in them

You will have to know what is running behind the graphql. You can use `graphw00f`

```bash
cd tools/graphwoof\

python3 main.py -t https://graphql.org/graphql/ -f #for fingerprinting
```

The next thing is getting the schema. The easy way to so that is by introspection. **Introspection** is a graphql feature that lets you query the schema itself

```json
{
_schema {
	types {
		name
		fields {
		name
		}
	}
  }
}
```

Graphql voyager turns graphql data to interactive graphs to let you see the relations and connections of graphql.

A lot of apps blocks introspection for security reasons there are many ways to bypass this or reconstruct the schema:
- Change the HTTP method from post to get
- Regex bypass it by adding new lines, comments and spaces in your introspection queries
- Sending invalid queries and the server might leak the fields in error responses
- You can brute-force it using a tool like `clairvoyance` 

```bash
clairvoyance https://graphql.org/graphql/ -o schema.json
```

## 01. Denial Of Service
It is vulnerable to DOS because of its flexibility ; You can deeply nest complex queries that they overwhelm the server(circular queries) or by using aliases -> this is running multiple queries at once ie:
```http
query {
	user1: user(id: "1") {name}
	user1: user(id: "1") {name}
	user1: user(id: "1") {name}...
}
```

tools  like `graphql-cop` can test for this

```bash
cd tools\graphql-cop
python3 graphql-cop -t <target url>
```

There is `Batchql` which specializes in to batch query

```bash
cd tools\batchql
python3 batchql -e <target url>
```

## 02. Rate Limiting Bypass
Traditional rate limiters counts the number of HTTP requests but with aliases you can make many requests once per minute

## 03. Authentication and Authorization Bugs
They are huge in graphql and commonly caused by missing field level authorization. There are some sensitive fields that should not be queried back to the user like `password, social security number` You can brute-force credentials using `crackql`

```bash
cd tools\crackql
python3 batchql -t <target url> -q login.graphql 0 -i user&password.csv -b 100
```

## 04. Information Disclosure
Is when the API leaks information it shouldn't eg: Field guessing where the server responds to us with the correct field (field suggestion)

## 04. CSRF
Graphql can be vulnerable to CSRF if it accepts get request and uses cookies a walk around can be changing x-content-type `header to x-www-form-urlencoded` and see if the server processes it


### What is CrackQL?

**CrackQL is a GraphQL security testing tool.**

It was designed to test whether GraphQL APIs have authentication vulnerabilities, particularly weaknesses involving login mutations.

It can help investigate:

- GraphQL authentication mechanisms.
- Login mutations.
- Password-related weaknesses.
- Authentication rate limiting.
- Account lockout protections.