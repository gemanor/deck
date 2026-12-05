theme: Plain Jane
footer: ![inline 58.5%](media/footer.png)
slide-transition: true

[.header: alignment(left)]

<br>
<br>
<br>
#[fit] The Unspoken Trade-offs of Fine-Grained Authorization
## Gabriel L. Manor @ AuthCon 2025

---

^ * Customer call two years ago
* I wasn't new to authz
* I was new at Permit.io

[.footer: ]
[.header: alignment(left)]
![left fit](media/me.jpg)

<br>
<br>
<br>
<br>

## Gabriel L. Manor

### VP of DevRel @ Permit.io

#### 🏅 Struggling with authorization for the last 10y

##### Not an ethical hacker, zero awards winner, dark mode hater.

---

^ Same as you're externalizing authentication, you should do for authorization.

> Authorization should be like authentication. Same as you're externalizing authentication, you should do for authorization.
> -- Gabriel L. Manor, 2023

---

^ And two years after, I know painfully that I was really wrong, and that every time I told that to either a customer, I did a kind of mistake. Not because you don't need to externalize authorization — you don't have a choice; you need to externalize authorization — but because authorization is not like authentication.
And the main reason — the reason why I call it “painfully” — is that authorization sits everywhere and with every aspect of your software, which is significantly different than authentication.

![inline 100%](media/auth-like-auth.png)

---

^ Since this is about customer identity, I will skip the long explanation of what is authentication and what is authorization. But of course, today we are going to talk about authorization, permissions, and the way we should incorporate trade-offs when we implement that in our software — especially when we externalize that.
Before we are starting, let's talk about the reason why we call this talk "The Unspoken Trade-offs of Fine-Grained Authorization", and what is fine-grained authorization, and why it brings such different trade-offs to our software.

| | Authentication | Authorization |
| --- | --- | --- |
| Purpose | **Verifies** user identity | Determines user **permissions** |
| Scope | Applies to **all** users | Specific to **each** user's role or status |
| Issued by | Identity **provider** | **Any kind** of data |
| Information | Username, social identity, biometrics, etc. | User roles, permissions, policy, external data, etc. |
| Validity | Until credentials change or are revoked | Per permissions check |
| Used | Once per session (typically) | Multiple times per session |
| Uniqueness | Unique to an individual user | Unique to a principal, action and resource |
| Changeable | Require session revocation | Yes (permissions can be updated, etc.) |
| Permissions | One (to access the system) | Multiple (to read, write, update, delete, etc.) |
| Revocation granularity | All at once (user is denied access) | One permission at a time |
| Transferable | No (credentials should not be shared) | Yes (policy can be applied to other users) |


---

^ Why are we getting so much changes in authorization? Why is it so complex? 4 trends

![inline 100%](media/refactor.png)


---

^ The first one is the cloud-native manner that we have today, and the microservices. Even if you're using a monolith, you're probably deploying your software in a way that is aimed for micro... It means a software does not need to be modeled in microservice pieces of code. The way that we are serving one giant software to millions of customers from different organizations with different data silos means that we actually need to find a way to streamline policies — streamline authorization — better across all our software.

![inline 100%](media/cloudnative.png)

---

^ The second one is the amount of data that we are processing in our application, and I think this is the most significant one. Our applications — today you can build any logic in seconds. You can just go to LowCode, to V0, and you are building a whole logical software, really without even writing a line of code. The problem starts with the data that these applications contain, or the application outreach, right?

![inline 100%](media/data-explosion.png)

---

^ We also... it's a tweet from that person that just learned not to share the environment variable with anyone on the internet and got roasted for that. So the amount of the data and the way that our applications are built of data make authorization super important — much more than just authenticating a user.

![inline](media/vibe-tweet.png)

---

^ The third one is the way that we are shipping our software. Velocity is about delivery every hour. And that means we need to make sure nothing breaks every hour that we are actually shipping software.

^ If you look at a typical GitHub Action or whatever CI environment, you probably see that you don't have real control. If you just incorporate authorization or do inline code, that means every code delivery can break your authorization. It's really hard to maintain, really hard to track.

![inline 100%](media/deployment.png)

---

^ And the fourth — and this is the slide I really like — is the user requirement. First, it's proactive requirement. The user actually wants security features. They want to own their data. And that means you really need to keep your authorization fine-grained and externalized.

![inline 100%](media/traffic_signs.png)


---

^ This trends lead to the fact that coarse and imperative statements are not enough.

![inline](media/coarse-funny.png)


---


^ What Is Fine-Grained Authorization?
With that in mind, let's understand what separates the fine-grained authorization from coarse-grained authorization.

#[fit] What is Fine-Grained Authorization (FGA)?

---

^ So, one of the definitions that I heard and I really like is that fine-grained authorization is another factor to our authorization decision.

^ If we are looking at coarse-grained authorization, we only have one factor that affects the whole decision. A policy decision always builds from a user, action, and resource. That doesn't matter if that's fine-grained or coarse-grained — it always builds from these three arguments: the user that tries to do something on a particular resource.

<br>
<br>
<br>

```javascript
check(user, action, resource);
```

---

^ If we are doing the fine, you probably have one factor on every component here. Maybe the user is the identity, and that’s all — maybe the role that is assigned to that identity, the action, the resource — and the formula is always a direct result of these three arguments.

^ In fine-grained authorization, we are incorporating more factors into these three arguments, these three decisions.

```javascript
check(
  // the user object
  {
    // the user key
    key: "john@permit.io",
    // just-in-time attributes on the user
    attributes: {
      location: "England",
      department: "Engineering",
    },
  },
  // the action the user is trying to do
  "create",
  // Resource
  {
    // the instance of the resource
    type: `document:${docId}`,
    // the tenant the resource belong to
    tenant: "companyB",
  }
);
```

---

^ Two Approaches to Fine-Grained Authorization
Today, there are two main approaches for creating this into fine-grained authorization.

#[fit] **Conditions** vs. **Relationships**

---

^ The first one is by using extensive policies, fine-grained policies. Usually, if we are looking at the XAC — X-based Access Control — this one is going more with Attribute-Based Access Control. We are taking more and more attributes, building conditions on top of these attributes, and making the components of this evaluation way more fine-grained than they are without these attributes.

![inline](media/abac.png)

---

^ And the second is Relationship-Based Access Control. Relationship-Based Access Control determines the relationship between the data that we have. It could be the direct relationship between the user and the resource — a user can be, for example, an owner of a resource — but it could also be relationships between users and relationships between resources that create implicit grants of these users and resources.

![inline](media/rebac.png)

---

^ So that’s, in general, the... the main trend. The second trend — the Relationship-Based Access Control — brought in 2018, a year when Google actually released a paper called Google’s Zanzibar, that described the way they do Relationship-Based Access Control by modeling everything into a graph.

^ And the way you actually know if a user is allowed or not allowed to perform an operation is to traverse the graph and find the relationship that a particular user entity has to a particular resource entity.

^ And this one is very trending today. Many users use Google Zanzibar over policy-based systems.

![inline](media/zanzibar_paper.png)

---

^ Policy vs. Relationship Implementations
I'm not going to dive deeply into the implementation that you have today, but I’ll say that there are many solutions or implementations for each one. I did a slide if you want.

^ So Open Policy Agent — and that’s something we do in Permit — you can probably incorporate both Google Zanzibar and policy-based into it. You have AWS Cedar, that is for very high-level Attribute-Based Access Control. You have the SpiceDB and OpenFGA — open-source implementations for Google Zanzibar — and so on. You have policy engines that do mostly the Attribute-Based Access Control.

[.autoscale: true]
[.text-emphasis: color(#9B5EE5)]

| | *Policy* | *Relationship* | *Multi-Purpose* |
|------|----------|--------|-----------|
| *Examples* | AWS Cedar <br>XACML Alfa | OpenFGA<br>SpiceDB | Open Policy Agent |
| *Main Model* | Attribute/Policy-based<br>(ABAC/PBAC) | Relationship/graph-based (ReBAC) | Flexible, supports both ABAC and ReBAC |
| *Best For* | Comprehensive rule-driven access | Complex, data-driven relationships | Hybrid or evolving needs |


---

^ Trade-offs of Each Approach
Before we are diving into the trade-offs, let's talk about the main trade-offs of each one of the approaches.

^ When looking at policy-based access control, the main trade-off is that data is hard to help us with policy decisions. When we want to make our decisions based on data, we probably have kind of consistency of read-your-writes. We want the conditions to be with the most accurate data that we have.

^ So what we usually do is having the data synchronized to the system in async or directly in the check function. And then the policy engine evaluates the decision that we are trying to do.

^ With Google Zanzibar, the main trade-off is that we need to store a centralized, huge, giant database of the data that we have. This is a simple trade-off.

![inline 100%](media/decision-venn.png)

---

^ And actually, that’s not a real problem because Opal — the open-source tool developed by Permit, and Permit itself — is allowing you to balance between the need of Relationship-Based Access Control with Zanzibar and policy-based access control, Attribute-Based Access Control, by providing you three ways of consistency — three ways to synchronize your data.

![inline 100%](media/opal-diagram.png)

---

^ So the first one is eventual consistency. You have a policy engine. This policy engine is the engine that knows to analyze the data, and you can synchronize the data in an event-driven manner. And this data actually gets into the PDP. And when you are trying to do an evaluation, it might not get the latest data, but at least it will update the data as soon as the next time decision will happen.

^ The other kind of support is on-demand consistency, where your decision waits for the data to update. So when you are trying to do a decision, then the Policy Decision Point checks if the data is up-to-date, or if it should update, or if there is now transactional data happening — and waits for that. That also supports decentralized systems, but it might be the slowest one, and we can say that in some Zanzibar implementations, it can even take seconds — which is not something you'd like to allow when you do fine-grained authorization.

^ And the third one is read-your-write consistency, where you actually send all the attribute data, all the context, with the check function. The problem with that is that when you do a decentralized policy decision, it means you need to make sure that other instances actually synchronize with your data.

![inline 30%](media/consistency.png)

| | _Eventual Consistency_ | _Strong (On-Demand) Consistency_ | _Read-Your-Writes Consistency_ |
|--|--|--|--|
| **Data Freshness** | Possibly stale | Always fresh | Fresh for the sender only |
| **Latency** | Low | High (can take seconds) | Low |
| **Evaluation Timing** | Immediate, no wait | Blocks until data is synced | Immediate with full context |
| **Update Mechanism** | Async/event-driven sync | Live query or pull at decision time | Caller provides all necessary data |
| **Decentralization Friendly** | Yes | Yes, but slower | Risk of drift across nodes |
| **Common Tradeoff** | Staleness vs. speed | Speed vs. consistency | Completeness vs. sync risk |
| **Use Case** | High throughput | Critical systems needing fresh state | Isolated decisions or stateless APIs |

---

^ A Real Example: Visit Authorization in Healthcare
But one requirement that came from a large HMO I worked with at Permit gave me a right way to define the possible trade-off when we are actually configuring policy — when we are configuring fine-grained authorization, when we are enforcing fine-grained authorization. And this example is what I want to show you today and discuss — about the way we can control the trade-offs of fine-grained authorization.

^ So the example is a decision that needs to happen on an object that's called a visit. We have visits in our system, and a visit object looks this way: each visit has an appointment ID, practitioner ID, diagnosis that happened, and an attribute of “concealed”.

```json
// Visit object
{
  "appointmentId": "1234567890",
  "practitionerId": "1234567890",
  "diagnoses": ["1234567890", "1234567890"],
  "concealed": false
}

// Practitioner object
{
  "id": "1234567890",
  "name": "John Doe",
  "advertised": true
}

// Diagnosis object
{
  "id": "1234567890",
  "name": "Diagnosis 1",
  "concealed": false
}
```

---

^ Now, a visit is allowed to be read only if this practitioner has an attribute of “advertised” that is true. So this practitioner needs to be advertised in the system — and that’s the only way we can actually allow this visit to be read.

^ And we also need that all the diagnoses are not concealed too. So the condition to show one visit is actually: check if the visit is not concealed, if all the diagnoses are not concealed, and the practitioner is actually advertised.

^ That's all — the three “min-ets” that we have for this one — and this kind of authorization decision gives us a glimpse on what are the possible trade-offs we can have when we are planning and enforcing fine-grained authorization.

```javascript
// Policy code
if (
  !visit.concealed &&
  !visit.diagnoses.some((d) => d.concealed) &&
  visit.practitioner.advertised
) {
  return true;
}
```

---

^ Option 1: Complex Policy Code
So if you're familiar with policy-based access control, this one can be kind of simple to implement, but the code itself can be very hard to maintain. And not only that, it can be hard to produce.

^ When we are doing Attribute-Based Access Control, one of the things that we'd like to do is continue to keep the user segmentation — it's something that's called user set — and the resource segmentation, right? So we probably — we want to create resource sets. The resource sets actually contain conditions of multiple attributes that we have.

^ So for example, here we are talking about a resource set.

^ Thank you. So let's talk about the first way: the policy-based access control. And this one is actually not that hard to write with policy-based access control.

^ Let’s take a look at an example of Rego code. Rego is the language of Open Policy Agent. It is a policy language where you declare rules. And then Open Policy Agent can get a request and decide if an authorization decision is allowed or not.

^ And to actually solve the condition that we just saw in the previous slide, we can write the following Rego code. You can see here that we are starting with a large “allow” block. We need all these lines in this block to return true in order to actually allow these visits and practitioners.

^ Actually, this one is kind of readable after you understand the principle of Rego — which is not easy to understand. But here’s the trade-off: for most developers, it's hard to understand. And for most developers, it’s really hard to write clean code in Rego. So that means to achieve this kind of condition — and most of the conditions at the end have some form of data mixed into it — this is where we need to consider mostly the trade-offs of fine-grained authorization.

^ And the first way, as shown here, is to actually write a complex policy-based access control policy code that will do that — but will be hard to reuse, hard to extend, and hard to maintain.

^ So the first trade-off is actually complex policy code.

```go
allow {
    input.resource.type == "visit"
    is_null(object.get(input.resource,"key",null))
    allowed_visit
    allowed_visit_diagnoses
    allowed_visit_practitioner
}

default allowed_visit_practitioner := false

allowed_visit_practitioner {
    conditionset.resourceset_advertised_5fpractitioner with input.resource.type as "practitioner"
    with input.resource.key as attributes.resource.practitioner_id with input.resource.attributes as {}
}

default allowed_visit_diagnoses := false

allowed_visit_diagnoses {
    every diagnosis in attributes.resource.diagnosis {
        conditionset.resourceset_non_5fconsealed_5fdiagnosis with input.resource.type as "diagnosis"
        with input.resource.key as diagnosis
    }
}

default allowed_visit := false

allowed_visit {
    conditionset.resourceset_non_5fconsealed_5fvisit with input.resource.attributes.appointment_id as null
}
```

---

^ Option 2: Application Logic Instead of Complex Policy
The second trade-off that we can do to enforce this actual policy is: instead of making our policy code complex, we keep our policy code simple — and make some conditions in our application code.

^ The way to keep Attribute-Based Access Control simple is actually keeping the conditions of the policy that we have with what we call user set and resource set.

^ User set and resource set mean, if you're for example using RBAC — right? — so you have this kind of table. You have users that you segment into roles, and you have resources that you segment into resource types. And then you can have checkboxes of what a user can or cannot do.

^ So this screenshot is from the Permit user interface. That’s the way we are allowing even non-developers to write policies.

![inline](media/resource_set.png) ![inline 100%](media/policy-editor.png)

---

^ And the same we can do with Attribute-Based Access Control. We are encapsulating each of these columns or rows with conditions.

^ So for example, if you are looking at a single condition of a visit, it looks this way. And we can create three conditions — one for a visit...

^ One for a visit. And then our enforcement code will look like this one. So we'll bulk check, we'll map all the visits, and we'll run a bulk check for: if visit, about a visit, the diagnosis, and the practitioner.

^ And in this way, we are keeping our policy very simple. We are still keeping it in a table — just the users and resources on one hand — and exporting the complex logic of the fine-grained decision into the application code.

^ The problem here is that you are keeping some logic in your application, and it does not stand in the maintenance and velocity that we already mentioned. And that could be hard when you actually want to export your conditions.

^ So the second trade-off is to keep the policy-as-code approach — to keep the Attribute-Based Access...

```javascript
const filterList = await Promise.all(
  Visit.map((visit) => {
    return permit.bulkCheck([
      {
        user,
        action,
        resource: {
          type: "Visit".toLowerCase(),
          attributes: { ...visit },
        },
      },
      ...visit.diagnosis.map((diagnosis) => ({
        user,
        action,
        resource: {
          type: "Diagnosis".toLowerCase(),
          key: diagnosis,
        },
      })),
      {
        user,
        action,
        resource: {
          type: "Practitioner".toLowerCase(),
          key: visit.practitioner_id,
          tenant: "default",
        },
      },
    ]);
  })
);
return filterList.map((check) => !check.some((filter) => filter === false));
```

---


^ Option 3: Relationship-Based Access Control (ReBAC)
The other way around is to use Relationship-Based Access Control — but here we have another trade-off.

^ Let’s see how we can model this with Relationship-Based Access Control.

^ The problem that we have with this kind of relationship is that we actually need an extra element to determine the decision we should do here.

^ If we're looking back on the complex decision that we had — if you remember — we had this visit, practitioner, and diagnosis. And each of them needs to be true. We have a kind of AND condition on all the elements. Each of them needs to meet some condition equals true in order to actually mark this particular visit as true.

![inline](media/simple-rebac.png)

---

^ If we just need the implicit relationship between the objects, between the entities, then we can just put in the graph each entity and then traverse in the graph — say if a resource is allowed, okay, right. And then if a visit is allowed, then we can continue, and if this diagnosis is allowed, okay, we can continue.

^ But here we need to find one entity in the graph that will point us to the fact that all the other resources — all the other entities — are actually allowed for the users.

![inline](media/bool-mark.png)

---

^ And this trade-off of manipulating or massaging data... we need — as you can see in the graph here (I'll not go over the graph and I know for many of you, this graph is hard to understand. Even I’m not sure that I remember every point here. I’ll be happy to explain that later in detail) — but for now, what you can see clearly is that you need another entity in the graph in order to allow a user.

^ The entity is actually the bookmark. This is an entity that allows the graph to traverse and understand that all the three conditions exist in one visit that we are trying to show.

```javascript
for (let diagnosis of Diagnosis) {
  await permit.api.resourceInstances.create({
    resource: "diagnosis",
    key: diagnosis.id,
    tenant: "default",
    attributes: { ...diagnosis },
  });
  if (!diagnosis.concealment) {
    await permit.api.relationshipTuples.create({
      object: "diagnosis:" + diagnosis.id,
      subject: "bool_mark:1",
      relation: "non_concealed_diagnosis",
    });
  }
}
```

---

^ So the third possible trade-off is that when we are actually creating the instance in our system, we need to massage it and create relationships to this bookmark. And indeed, that allows us to provide very simple enforcement function in our code, but still requires us to massage the data a lot before we try to do that.

```javascript
const permissions = await permit.getUserPermissions(
  "fga_user",
  ["default"],
  Visit.map(({ appointment_id }) => `visit:${appointment_id}`)
);
```

---

^ Summary of Trade-offs
So, to summarize: when we have a fine-grained authorization that needs — or for every fine-grained authorization that probably includes both data and conditions to allow the user to view or to do something — we need to consider one of three trade-offs:

^ Complex policy code

^ Complex enforcement code

^ Or a lot of data manipulation

^ And that’s the thing that you actually need to consider.

![inline 100%](media/decision-venn.png)

---

^ Permit’s Solution
I want to show you here an approach we did in Permit to do that.

^ So one thing that we added — similar to relational databases — for cases (this was a solution we did for this particular HMO), we said that for cases where you actually have only one level of relationship — so in our case, the relationship is direct; it's not two-level, it’s not a circular dependency — then we are allowing, in our attribute code, in our Attribute-Based Access Control system, to create conditions with a one-level relationship that depend also on the...

^ And that’s the way we actually solved that. In a way that keeps the policy code kind of simple, because you can keep all the conditions that you’re actually trying to keep clean and reusable and easy to maintain — still externalize it — and you’re still keeping data the same as it was before you incorporated it into the software, into the policy engine.

```json
{
  "allOf" : [
    { "resource.concealed" : { "equals" : false } },
    { "resource.practitioner_id" : {
      "object_match" : {
        "match" : {
          "is_advertised" : { "equals" : true }
        },
        "fk_resource_type" : permitio_resource.practitioner.key,
      }
    } },
    {
      "resource.diagnosis" : {
        "all_match" : {
          "match" : {
            "concealment" : { "equals" : false }
          },
          "fk_resource_type" : permitio_resource.diagnosis.key,
        }
      }
    },
  ],
}
```

---

^ Final Advice and Closing Thoughts
So let’s try to summarize the things that we want to do:

^ We want to keep the enforcement functions super clean.

^ We want the enforcement functions to always accept three arguments — do not combine more conditions into the way that we actually enforce a policy decision.

^ We want to create conditions that are simple and reusable.

^ And we want to minimize the data manipulation before we are...

^ And with these three in mind, you can always — when a complex fine-grained permission, a fine-grained decision comes into place — try to find the right way to consider the trade-offs and do better fine-grained authorization decisions.

^ There is no silver bullet here, of course. It depends on your system.

[.autoscale: true]

# Best Practices for Advanced FGA Systems 

1. Use a Policy-Based Authorization System
2. Keep Policy Code Simple and Reusable
3. Minimize Data Manipulation
4. Decouple Policy and Enforcement
5. Know Your Consistency Trade-offs

---

[.header: alignment(left)]

![right 130%](media/qr.png)

^ And return to the beginning of my talk: authentication is not like authorization, not because they are different, but because they have very different functions in our software.
I know that these talks were at a very high level, and we can dive into every five minutes of this talk for another 30-minute talk.
So I’m really inviting you to join me for the lunch — we’re just starting the lunch after — and discuss about fine-grained authorization, trade-offs, and the way that we can actually make it more accessible. Enable developers with better security and identity security.

<br>
<br>

# Thank You :pray:

## Read the article :point_right:

### linkedin.com/in/gemanor

### Twitter **@gemanor**
