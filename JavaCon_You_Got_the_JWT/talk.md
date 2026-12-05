theme: Plain Jane
footer: ![inline 58.5%](media/footer.png)
slide-transition: true

[.header: alignment(left)]

<br>
<br>
<br>
#[fit] You've Got the JWT, Now What?
## Gabriel L. Manor @ JCon OpenBlend 2025

---

^
* Trivia style question in job interviews: What is JWT?
* Next: Token

# What is JWT?

---

# JWT is a **token**

---

^
* Most common answer: it's a token
* Next: It's a token for web applications

#[fit] JWT is a **token** for **web** applications

---

^
* The advanced answer: It's JSON structured token for web applications
* Next: My next question is: What is JWKs?

#[fit] JWT is a **JSON** structured **token** for **web** applications

---

[.autoscale: true]
[.build-lists: true]
[.text-strong: color(#974EF2)]

<br>

- **Token**-Based Security
    - Federated/Distributed **Web**-Based Architecture<br>
        - Verifiable and Decentralized **JSON** data

---

[.footer: ]
[.header: alignment(left)]
![left fit](media/me.jpg)

<br>
<br>
<br>
<br>

## Gabriel L. Manor

### VP of DevRel @ Permit.io

#### 🏅 Struggling with identities for the last 10y

##### Not an ethical hacker, zero awards winner, dark mode hater.

---

# Agenda

1. What?
2. Why?
3. Where?
4. How?
5. What's next?

---

# **What are JWTs?**


---

^ Short explanation of the JWT structure

![inline 37%](media/jwt_structure.png)

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWUsImlhdCI6MTUxNjIzOTAyMn0.
KMUFsIDTnFmyG3nMiGM6H9FNFUROf3wh7SmqJp-QV30
```

---

^ The JWT payload fields

```json
{
    // Unique identifier for the subject/user
    "sub": "1234567890",
    
    // Time when the token was issued (in seconds since Unix epoch)
    "iat": 1516239022,
    
    // Time when the token expires (in seconds since Unix epoch) 
    "exp": 1516242622,
    
    // Who issued this token
    "iss": "https://auth.example.com",
    
    // Intended audience for this token
    "aud": "https://example.com",
    
    // Time before which the token should not be accepted
    "nbf": 1516239022,
    
    // Unique identifier for this token
    "jti": "unique-jwt-id-123",
    
    // Custom claims
    "name": "John Doe",
    "admin": true
}
```

---

^ JWT is part of an ecosystem

[.autoscale: true]
[.build-lists: true]
[.text-emphasis: color(#974EF2)]
[.list: line-height(1), bullet-character()]


- *JSON Web Signature (JWS)* - Refers to the signature part of the JWT, usually the method that sign the JWT data
- *JSON Web Encryption (JWE)* - A method to secure the payload of the JWT by encrypting it, so the data is both confidential and verifiable
- *JSON Web Key (JWK)* - A public key that can be used to verify the signature of a JWT so they can manage in a self-validated way
- *JSON Web Algorithms (JWA)* - The available encryption and signing algorithms for the JWT, so libraries can standardize the way they handle the JWT
- *JSON Object Signing and Encryption (JOSE)* - A set of standards for signing and encrypting JSON objects, including JWT, JWS, and JWE


---

# **Why are JWTs so ~~important~~ popular?**

---

^ In short? It because of the word: Self

# **Self**

--- 

^ JWTs are self-contained and self-validated

[.text: alignment(center), text-scale(1.5)]

<br>

# **Self**

[.column]

Contained

[.column]

Validated

---

^ Back in time: Token vs. Session Authentication

![inline](media/session-based.png)

---

![inline](media/session-based-problems.png)

---

![inline](media/token-based.png)

---

^ But then identity became Distributed, Federated, and Decentralized and it gives token based authentication an advantage

![inline 100%](media/token-vs-session.png)

---

^ The standard that aimed to solve these three problems was OAuth 2.0

![inline](media/oauth.png)

---

^ OAuth 2.0 had a problem, Opaque tokens create complexity because the client need to do a roundtrip to the server to get the token

![inline](media/opaque-vs-jwt.png)

---

![inline 100%](media/iam-oauth.png)

---

^ And then OIDC came - a layer on top of OAuth 2.0 that standardizes the way to verify and get data from the token

[.autoscale: true]

> OpenID Connect enables application and website developers to launch sign-in flows and receive verifiable assertions about users across Web-based, mobile, and JavaScript clients. And the specification suite is extensible to support a range of optional features such as encryption of identity data, discovery of OpenID Providers, and session logout.
-- Nat Sakimura, OpenID Foundation

---

![inline](media/oidc.png)

---

^ JWT win

![inline 100%](media/token-vs-jwt.png)

---

^ See how helpful is JWT in the implicit grant flow of OAuth 2.0

# JWTs in OAuth Implicit Grant Flow

![inline](media/implicit-grant.png)

---

^ Another point that makes it popular in OAuth but for wrong reasons is OAuth scopes

#[fit] OAuth = Open ~~Authentication~~ Authorization

---

^ OAuth scopes are a way to limit the access to the resources

```json
{
  "scopes": [
    "read:profile",
    "write:profile", 
    "read:email",
    "read:contacts",
    "write:contacts",
    "admin:users"
  ]
}
```

---

# **Where are JWTs used?**

---

# Authentication, Authorization, and Accounting

- Authentication - JWT is a keystone of verifying subject (user, workload, machine, etc.) identity
- Authorization - JWT contains claims and entitlements that used to verify the subject's permissions
- Accounting - JWTs allow centralized auditing and logging of the subject's actions

---

^ The biggest power fo the jwt is to decouple the AAA logic while keeping the state in the token


![inline](media/feedback-loop.png)

---

^ It is also important to understand the various token types that commonly used in OAuth and OIDC flows

[.autoscale: true]
[.build-lists: true]
[.text-emphasis: color(#974EF2)]
[.list: line-height(1), bullet-character()]


# Token Types

- *Access Token* - (usually) short lived token that is used to access the resource
- *Refresh Token* - long lived secured token that is used to refresh the access token
- *ID Token* - token that contains the user's identity information, it is usually not used to access the resource

---

^ Working with JWTs contains multiple lifecycle to manage - some need to be automated, some need to be managed manually

# JWT Management Lifecycle

![inline](media/jwt-lifecycle.png)

---

# **How to work with JWTs?**

---

^ The first thing to consider is the token lifecycle - how long each token token is valid for

## Experience **vs.** Security
#[fit] **Short** vs. **Long**
# Lived Tokens

---

^ JWT storage - cookie vs. local storage vs. session storage

[.text: alignment(left)]

| Storage Method | Pros | Cons |
|---------------|------|------|
| **HTTP-Only Cookie** | • Protected from XSS<br>• Automatic CSRF protection<br>• Secure by default<br>• Can be restricted to HTTPS | • Limited size (4KB)<br>• Sent with every request<br>• Domain restricted |
| **Local Storage** | • Persists after browser close<br>• Large storage capacity<br>• Easy to access | • Vulnerable to XSS<br>• No automatic expiration<br>• Accessible by any script |
| **Session Storage** | • Cleared on tab close<br>• Isolated per tab<br>• No persistence | • Vulnerable to XSS<br>• Limited to tab lifetime<br>• No automatic expiration |

---

^ The biggest anti pattern - use JWT as a data base for access control **decisions**

[.column]
```json
{
  "sub": "1234567890",
  "claims": {
    "can_edit": ["order:123", "order:456"],
    "can_approve": ["payment:789", "payment:012"],
    "can_delete": ["comment:345"],
    "can_manage": ["team:567", "team:890"]
  },
  "exp": 1516239022
}
```


---

<br>

> "Look, attackers always go for the easy stuff - weak algorithms, tokens that never expire, static keys, and missing HTTPS. That's just how they operate."
-- John Bradley, JWT Co-Inventor

---

# **What's next?**

---

# **Fine-Grained Authorization**

---

^ The old world is RBAC, but probably not efficient

![inline](media/coarse-funny.png)

---

^ Attribute based access control (ABAC) is a more fine-grained approach

![inline](media/abac.png)

---

^ Rebac

![inline](media/rebac.png)

---


^ The new world is fine-grained authorization

![inline](media/abac-and-rebac.png)

---

^ OPAL Architecture

![inline](media/opal_arch.png)

---

# AI Access Control

---

![inline](media/propmt-protection.png)

---

![inline](media/rag-security.png)


---

![inline](media/ai-tools.png)

---

![inline](media/response-ai.png)

---

![inline 100%](media/cascade-ids.png)

---


[.header: alignment(left)]

![right 130%](media/qr.png)


<br>
<br>
<br>

# Thank You :pray:

#### linkedin.com/in/gemanor | Let's Connect :point_right:

#### Twitter **@gemanor**
