Microsoft Entra ID, formerly known as Azure Active Directory (Azure AD), is Microsoft's cloud-based identity and access management service

### Why OAuth 2.0?

> "Instead of implementing authentication ourselves, we delegate identity management and authentication to a trusted Identity Provider such as Microsoft Entra ID. OAuth 2.0 helps with authorization, and OpenID Connect is commonly used when we need user authentication."

- Writing our own authentication code is usually **not a good idea** because it increases complexity and security risks.
- We would need to **store and maintain user information** ourselves.
- We would need to properly **secure user credentials and user data**.
- Handling **username/password transmission, password hashing, login sessions, token generation, expiration, etc.** becomes our responsibility.
- Instead, we can use an established identity provider such as **Microsoft Entra ID (Azure AD)** to handle authentication securely.

### High-Level Flow

For example, using **OAuth 2.0 with Microsoft Entra ID**:

```text
User
  ↓
Our Website / Application
  ↓
Redirect to Microsoft Entra ID
  ↓
User logs in
  ↓
Entra ID validates the user
  ↓
Entra ID sends authorization response / token
  ↓
Our Application uses the token
  ↓
User gets access to protected resources
```

**Important:** OAuth 2.0 itself is mainly an **authorization framework**. For user login/authentication, we commonly use **OpenID Connect (OIDC) on top of OAuth 2.0**.

### Identity Provider (IdP)

An **Identity Provider** is a service that manages user identities and performs authentication.

Examples:

- Microsoft Entra ID (Azure AD)
- Google
- Okta
- Auth0

For example:

```text
Our Application
      ↓
Microsoft Entra ID
      ↓
User authentication
      ↓
Token
      ↓
Our Application
```

### Identity Service

You can think of an **Identity Service** as the service/component responsible for identity-related operations such as:

- User authentication
- User identity management
- Token handling
- Authorization-related operations

But **don't define Identity Provider as "storage where user data is stored."**

Better definition:

> **Identity Provider (IdP): A trusted service that stores/manages identities and authenticates users on behalf of an application.**

The IdP may have a user directory behind it, but the **IdP is the service**, not just the database.

> We use Azure AD B2C when we use another service provider or else azure ad will be indetity service as well as service

---------------

### JWT Token — JSON Web Token

A **JWT (JSON Web Token)** is a token used to securely pass information between parties.

After successful authentication/authorization, the **Authorization Server** can issue a token to the client.

JWT has **3 parts**:

```text
Header.Payload.Signature
```

### 1. Header

Contains information about the token, mainly:

- **alg** → Algorithm used to create the signature
- **typ** → Token type, usually `JWT`

Example:

```json
{
  "alg": "RS256",
  "typ": "JWT"
}
```

### 2. Payload

Contains **claims**, which are information about the user/token.

Common claims:

- `sub` → Subject/User ID
- `iss` → Issuer/Provider
- `aud` → Audience — who the token is intended for
- `exp` → Expiration time
- `iat` → Issued at
- `name` → User name
- `roles` / `scope` → Permissions or access information

Example:

```json
{
  "sub": "12345",
  "name": "Swapnil",
  "iss": "Microsoft Entra ID",
  "aud": "my-api",
  "exp": 1791300000
}
```

### 3. Signature

The signature is used to **verify that the token has not been modified** and that it was issued by a trusted party.

Conceptually:

```text
Signature =
  Hash(
    Base64(Header) +
    "." +
    Base64(Payload),
    Secret/Private Key
  )
```

The API can validate the signature using the appropriate **secret/public key**.

### Important Interview Point

**JWT is encoded, not encrypted by default.**

So don't put sensitive information like:

```text
password
credit card number
```

inside the JWT payload.

Anyone who has the token can decode the header and payload. The **signature protects integrity**, not confidentiality.

### Easy way to remember

```text
Header     → How is the token signed?
Payload    → What information/claims are inside?
Signature  → Has the token been modified?
```
--------

### Tenant in Azure / Microsoft Entra ID

> A tenant in Microsoft Entra ID represents an organization's directory and provides an identity boundary for its users, applications, groups, and authentication configuration.

- A **Tenant** represents an **organization/directory** in Microsoft Entra ID.
- It provides a **separate boundary** for an organization's users, applications, groups, and identity settings.
- In a **multi-tenant application**, different customers/organizations can use the same application while their identities remain separated by their respective tenants.
- Each tenant has its own **Tenant ID**, which uniquely identifies the directory.
- **Tenant = Microsoft Entra ID directory** (previously called Azure Active Directory / Azure AD).

Example:

```text
Our SaaS Application
       ↓
 ┌───────────────┐
 │ Tenant A      │ → Company A users
 ├───────────────┤
 │ Tenant B      │ → Company B users
 ├───────────────┤
 │ Tenant C      │ → Company C users
 └───────────────┘
```
---

### Tenant / Microsoft Entra ID

- When we create/use a Microsoft account or Azure account, Microsoft Entra ID can have a **default directory (tenant)** associated with it.
- Every tenant has a unique **Tenant ID**.
- We can use **Manage tenants** to view and switch between tenants/directories that we have access to.
- **Create tenant** → Used when we need to create a new Microsoft Entra ID directory, for example for another organization/customer.
- **Add users** → In the Entra ID tenant, an administrator can create users under **Users → New user**.
- Users can also be added/invited as **Guest users** when they are from another organization.

### Application Registration

When we want our application to use Microsoft Entra ID:

```text
Microsoft Entra ID
      ↓
App registrations
      ↓
Register application
      ↓
Application created
      ↓
Client ID (Application ID)
Tenant ID
```

After registering an application, we get important values such as:

- **Application (Client) ID** → Identifies our application.
- **Directory (Tenant) ID** → Identifies the Entra ID tenant.
- **Client Secret / Certificate** → Used by confidential applications to authenticate themselves.

Example:

```text
Tenant ID  → Which organization/directory?
Client ID  → Which application?
```

### Simple Example

Suppose **ABC Company** has an Entra tenant:

```text
ABC Company
    ↓
Tenant ID: T123
    ↓
Users
    ├── Swapnil
    ├── Rahul
    └── Amit

Applications
    └── ABC Web App
         ↓
      Client ID: C456
```

So when the application sends an authentication request, **Tenant ID + Client ID** help identify **which directory and which application** are involved.

**One important correction:** Don't say *"Client ID is used from App Registration"* only. Better:

> **When we register an application in Microsoft Entra ID, Microsoft creates an Application (Client) ID that uniquely identifies our application.**

---

> "In a .NET Core API integrated with Microsoft Entra ID, I register the API as an App Registration and get the Tenant ID and Client ID. I keep these values in configuration and don't hard-code them. For production, secrets are stored in Azure Key Vault and accessed using Managed Identity. The API uses Microsoft Identity Web/JWT Bearer authentication to validate the incoming access token based on the tenant, issuer, audience, signature and expiration."

### 1. Register API in Microsoft Entra ID

First register your API:

```text
Microsoft Entra ID
   ↓
App registrations
   ↓
New registration
   ↓
My .NET API
```

You get:

```text
Tenant ID  → Identifies the Entra directory
Client ID  → Identifies your API application
```

For example:

```text
TenantId = xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
ClientId = yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy
```

---

### 2. Store them in configuration

For local development, you can have:

```json
{
  "AzureAd": {
    "TenantId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "ClientId": "yyyyyyyy-yyyy-yyyy-yyyyyyyyyyyyyyyy"
  }
}
```

But **don't put Client Secret in `appsettings.json` or source control**.

For production, use something like:

**Azure Key Vault** + **Managed Identity** for secrets.

---

### 3. Configure JWT Authentication in .NET

With Microsoft Identity Web, configuration can be simple:

```csharp
builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddMicrosoftIdentityWebApi(builder.Configuration.GetSection("AzureAd"));
```

Then:

```csharp
builder.Services.AddAuthorization();
```

And middleware:

```csharp
app.UseAuthentication();
app.UseAuthorization();
```

Your API can then protect endpoints:

```csharp
[Authorize]
[ApiController]
[Route("api/[controller]")]
public class UsersController : ControllerBase
{
}
```

### 4. What happens when request comes?

```text
Angular / Client
      |
      | Access Token
      ↓
.NET API
      |
      | Validate JWT
      ↓
Microsoft Entra configuration
      |
      | Check:
      | - Signature
      | - Issuer
      | - Audience
      | - Expiration
      ↓
   Authorized
      ↓
 API Controller
```

### What are Tenant ID and Client ID used for?

Think of it simply:

```text
Tenant ID
   ↓
Which Entra ID directory?

Client ID
   ↓
Which application/API?
```

For an API, the **Client ID identifies the API application registration**.

### Important: Client Secret

For a normal API that is **only validating access tokens**, you generally don't need to put a client secret in the API.

The API validates the incoming JWT using Entra ID's signing keys.

```text
Client Secret
   ↓
Used when the application needs to authenticate
itself to another service.

JWT validation
   ↓
Does NOT normally require your API's client secret.
```
----

### Callback / Redirect URL

The **Redirect URI (Callback URL)** is the URL where Microsoft Entra ID sends the user **back to our application after authentication**.

Example:

```text
User
 ↓
Our Angular App
 ↓
Microsoft Entra ID
 ↓
User Login
 ↓
Redirect URI
 ↓
Our Angular App
```

Example:

```text
https://myapp.com/auth/callback
```

For local development:

```text
https://localhost:4200/auth/callback
```

We configure this URL in:

```text
Entra ID
 → App registrations
 → Our Application
 → Authentication
 → Redirect URIs
```

**Important:** The redirect URI must match the URI configured in the App Registration.

---

### Authentication → Token Selection

In App Registration, we may see options related to tokens such as:

- **Access token**
- **ID token**

For your OAuth 2.0 notes, remember:

**Access Token**

> Used by the client to call a protected API.

Example:

```text
Angular App
    ↓ Access Token
.NET API
```

**ID Token**

> Used to tell the application who the authenticated user is.

This is mainly related to **OpenID Connect**, not pure OAuth 2.0.

So don't say:

> "OAuth 2.0 uses ID token."

Better:

> **OAuth 2.0 → Access Token**  

> **OpenID Connect → ID Token**

For a typical Angular + .NET API application using Microsoft Entra ID, you may use **both**, but they have different purposes.

---

### How do we add users from our application?

We don't necessarily need to manually create every user from the Azure portal.

Our application can use **Microsoft Graph API** to manage users, if the application has the required permissions.

High-level:

```text
Our Admin Application
        ↓
Microsoft Graph API
        ↓
Microsoft Entra ID
        ↓
Create / Update / Manage User
```

For example, an admin in our application clicks:

```text
Create User
```

Our backend calls Microsoft Graph:

```text
POST /users
```

and Microsoft Entra ID creates the user.

**Important:** This requires appropriate **Microsoft Graph permissions** and proper admin consent.

For a SaaS application, there is another common approach:

```text
Customer's users
       ↓
Customer's Entra ID
       ↓
Login to our application
```

In that case, we don't create their users ourselves. Their organization manages its own users.

---

### App Service vs App Registration

They are **related, but they are NOT the same thing**.

This is an important interview point.

#### App Registration

Represents the **identity of your application** in Microsoft Entra ID.

It gives you things like:

```text
Client ID
Tenant ID
Redirect URI
API permissions
Client Secret / Certificate
```

Think:

> **App Registration = Identity/configuration of the application**

#### Azure App Service

This is where your **actual application is hosted/running**.

For example:

```text
Angular Application → App Service
.NET API            → App Service
```

Think:

> **App Service = Hosting**

### How they work together

```text
                  Microsoft Entra ID
                         ↑
                         |
                  App Registration
                  Client ID / Auth
                         ↑
                         |
User → Angular App → .NET API
                       ↑
                       |
                  Azure App Service
```

So:

> **App Registration handles identity/authentication configuration, while App Service hosts the application.**

They can be connected—for example, an App Service can use a **Managed Identity** or authentication configuration—but creating an App Service does **not** mean you automatically have the same thing as an App Registration.

---
Yes. Keep this part simple in your notes:

### Claims

A **claim** is a piece of information about the user or token.

Examples:

```text
name
email
user id
tenant id
role
scope
```

Example JWT payload:

```json
{
  "name": "Swapnil",
  "email": "swapnil@example.com",
  "tid": "tenant-id",
  "roles": ["Admin"]
}
```

Our API can use these claims to make decisions.

Example:

```csharp
[Authorize(Roles = "Admin")]
```

---

> **Claim = information about the user/token. Optional Claim = an additional standard claim that we explicitly configure when our application needs it and it isn't included by default.**

And remember:

```text
Claim
 ↓
What information is available?

Optional Claim
 ↓
What additional standard information do I need?
```
----

### App Registration vs Service Principal

> "An App Registration defines the application in Microsoft Entra ID, including its Client ID, redirect URIs and permissions. A Service Principal is the application identity created in a tenant that allows the application to authenticate and access resources according to its assigned permissions."


Think of it like this:

> **App Registration = definition/identity of the application**  

> **Service Principal = actual identity of that application inside a tenant**

### App Registration

When you register an application in **Microsoft Entra ID**, you create an **App Registration**.

It defines things like:

```text
Application
 ├── Client ID
 ├── Redirect URI
 ├── API permissions
 ├── Certificates / Secrets
 └── Supported account types
```

The App Registration is like the **blueprint/definition** of your application.

---

### Service Principal

A **Service Principal (SP)** is the identity of that application that exists **inside a specific tenant**.

It is what allows the application to:

- Authenticate itself
- Access Azure/Entra resources
- Get permissions assigned to it
- Perform actions on behalf of the application

### Simple Example

Suppose you create:

```text
App Registration
    ↓
My Real Estate App
    ↓
Client ID = ABC123
```

If this application is used by **Tenant A**:

```text
Tenant A
   ↓
Service Principal
   ↓
My Real Estate App
```

If the same application is used by **Tenant B**:

```text
Tenant B
   ↓
Service Principal
   ↓
My Real Estate App
```

So one App Registration can have **service principals in multiple tenants**.

### Easy analogy

Think:

```text
App Registration
= Application's blueprint

Service Principal
= Application's identity/instance in a tenant
```

------

### Role-Based Authentication / Authorization

> **Role-Based Authorization** — authentication confirms *who the user is*, while authorization decides *what the user can access*.

### App Roles

In **App Registration**, we can define roles for our application:

```text
App Registration
    ↓
App roles
    ↓
Create roles
    ├── Admin
    ├── Manager
    └── User
```

Example:

```text
Admin
 → Can manage users
 → Can manage configuration

Manager
 → Can view/manage team data

User
 → Can access normal features
```

### Assign Roles to Users / Groups

After creating the roles:

```text
Enterprise Applications
      ↓
Our Application
      ↓
Users and groups
      ↓
Add user/group
      ↓
Select Role
      ↓
Assign
```

For example:

```text
Group: HR-Managers
        ↓
Role: Manager
        ↓
Our Application
```

Users belonging to that group can receive the assigned application role.

### How does our .NET API use it?

The assigned role can appear in the access token as:

```json
{
  "roles": [
    "Manager"
  ]
}
```

Then our API can authorize based on the role:

```csharp
[Authorize(Roles = "Manager")]
public IActionResult GetEmployees()
{
    // Manager access
}
```

### Important distinction

```text
Authentication
    ↓
Who are you?
    ↓
Microsoft Entra ID

Authorization
    ↓
What are you allowed to do?
    ↓
Roles / Permissions
```
----

### 1. Standard claims

Many claims are automatically included by Entra ID.

You don't normally configure these manually.

For example:

```text
iss → Issuer
aud → Audience
sub → Subject
tid → Tenant ID
oid → Object ID
exp → Expiration
```

---

### 2. Optional Claims

If you need an additional **standard claim**, go here:

```text
Entra ID
  ↓
App registrations
  ↓
Your Application
  ↓
Token configuration
  ↓
Add optional claim
```

Then choose:

```text
ID token
Access token
SAML token
```

and select the claim you need.

For example:

```text
Token configuration
      ↓
Add optional claim
      ↓
Access Token
      ↓
email
```

---

### 3. Roles

If you want something like:

```text
Admin
Manager
User
```

you don't normally create these under Optional Claims.

Go to:

```text
App registrations
  ↓
Your Application
  ↓
App roles
  ↓
Create app role
```

Example:

```text
Display name: Admin
Allowed member types: Users/Groups
Value: Admin
```

Then assign the role:

```text
Enterprise Applications
  ↓
Your Application
  ↓
Users and groups
  ↓
Select User/Group
  ↓
Select Role
  ↓
Assign
```

The access token can then contain:

```json
{
  "roles": ["Admin"]
}
```

---

### 4. API Scopes

If you want to define **what the client is allowed to do with your API**, use:

```text
App registrations
  ↓
Backend/API Application
  ↓
Expose an API
  ↓
Add a scope
```

Example:

```text
Scope:
orders.read

Description:
Read customer orders
```

The frontend then requests that scope.

The access token can contain:

```json
{
  "scp": "orders.read"
}
```

---

### So remember this table

| Requirement | Where you configure it |
|---|---|
| Standard claims | Usually automatic |
| Additional standard claim | **Token configuration → Optional claims** |
| Admin/Manager/User | **App roles** |
| API permissions | **Expose an API → Scopes** |
| User/group assignment | **Enterprise Applications → Users and groups** |

### One important point

If you want a **completely custom claim**, such as:

```text
customerId
department
region
```

that's a different topic. In Entra ID, custom claims can involve **claims mapping / custom authentication extensions**, depending on the scenario.

For your current OAuth 2.0 notes, I would first remember:

```text
Optional Claims → Additional token information
App Roles        → Who can do what
Scopes           → What API access is allowed
```
-------

### 1. We have two App Registrations

```text
Microsoft Entra ID

    App Registration 1
    └── Frontend Angular App
         Client ID = FRONTEND-ID

    App Registration 2
    └── Backend .NET API
         Client ID = API-ID
```

---

### 2. Backend tells Entra ID what it exposes

In the **Backend App Registration**:

```text
Expose an API
    ↓
Define Scope
    ↓
api.read
```

For example:

```text
https://mycompany.com/api.read
```

This basically says:

> "My API exposes `api.read`, and another application can request permission to use it."

---

### 3. Frontend requests permission to Backend

In the **Frontend App Registration**:

```text
API permissions
    ↓
Add a permission
    ↓
My APIs
    ↓
Select Backend API
    ↓
Select api.read
```

Now Entra ID knows:

```text
Frontend App
     ↓
is requesting permission to
     ↓
Backend API
     ↓
api.read
```

**This is the important link between frontend and backend.**

---

### 4. User logs in

Angular redirects the user to Entra ID:

```text
Angular
   ↓
Microsoft Entra ID
   ↓
User Login
```

After successful login, Entra ID issues an **access token intended for the Backend API**.

```text
Entra ID
   ↓
Access Token
   ↓
Angular
```

The token contains things such as:

```text
aud → Backend API
scp → api.read
tid → Tenant ID
oid → User ID
exp → Expiration
```

The important part here is:

```text
aud = Backend API
```

It tells the API:

> "This token was issued for you."

---

### 5. Angular calls .NET API

Angular sends the token:

```http
GET /api/products

Authorization: Bearer eyJ...
```

So:

```text
Angular
   |
   | Access Token
   ↓
.NET API
```

---

### 6. .NET API validates the token

Your .NET API is configured with its Entra ID information:

```json
{
  "AzureAd": {
    "TenantId": "TENANT-ID",
    "ClientId": "API-ID"
  }
}
```

The API validates:

```text
✓ Token signature
✓ Issuer
✓ Audience
✓ Expiration
✓ Scope / Role
```

If everything is valid:

```text
200 OK
```

Otherwise:

```text
401 Unauthorized
```

or, if authenticated but lacking permission:

```text
403 Forbidden
```

---

## Complete picture

This is the diagram I recommend you remember:

```text
                    Microsoft Entra ID
                           │
                    User Authentication
                           │
                           ↓
                  ┌─────────────────┐
                  │  Angular App    │
                  │ Frontend App    │
                  └────────┬────────┘
                           │
                     Access Token
                           │
                           ↓
                  ┌─────────────────┐
                  │   .NET API      │
                  │ Backend App     │
                  └─────────────────┘
                           │
                     Validate Token
                           │
                           ↓
                    Allow / Reject
```

### Where is the Frontend ↔ Backend relationship defined?

**Primarily through:**

```text
Backend App Registration
        ↓
Expose an API
        ↓
Define Scope
        ↑
        |
Frontend App Registration
        ↓
API Permissions
        ↓
Request Backend Scope
```
----

### Typical Angular + .NET API + Entra ID

> **"OIDC is an authentication layer built on OAuth 2.0. In our Angular + .NET application, OIDC handles user login and provides an ID token, while OAuth 2.0 provides an access token that Angular uses to call the protected .NET API."**



You have:

```text
                Microsoft Entra ID
                       │
             OAuth 2.0 + OIDC
                       │
          ┌────────────┴────────────┐
          ↓                         ↓
   Angular Frontend             .NET API
   App Registration             App Registration
```

### 1. Register the Backend API

In Entra ID:

```text
App registrations
   ↓
Backend API
   ↓
Expose an API
   ↓
Add scope
```

Example:

```text
api.read
```

This is your **OAuth 2.0 authorization** setup.

---

### 2. Register the Frontend

Create another App Registration:

```text
App registrations
   ↓
Angular Application
```

Configure:

```text
Authentication
   ↓
Redirect URI
   ↓
https://localhost:4200/auth/callback
```

This is used during the **OIDC login flow**.

---

### 3. Give Frontend permission to API

In the Angular App Registration:

```text
API permissions
   ↓
Add permission
   ↓
My APIs
   ↓
Backend API
   ↓
api.read
```

Now Entra knows:

```text
Angular App
    ↓
is allowed to request
    ↓
Backend API
    ↓
api.read
```

---

### 4. User logs in — OIDC part

Angular redirects the user to Entra ID with OIDC information such as:

```text
client_id
redirect_uri
scope
response_type
```

Typically:

```text
scope =
openid
profile
email
api.read
```

The important one is:

```text
openid
```

`openid` tells Entra:

> "I want to authenticate the user using OpenID Connect."

Entra authenticates the user and returns an **ID Token**.

```text
User
 ↓
Angular
 ↓
Entra ID
 ↓
Login
 ↓
ID Token
 ↓
Angular
```

The ID token tells Angular:

> "This is the authenticated user."

---

### 5. Access token — OAuth 2.0 part

Because we also requested:

```text
api.read
```

the application can obtain an **Access Token** for your API.

```text
Angular
    ↓
Access Token
    ↓
.NET API
```

The API validates the access token.

---

## Complete flow

```text
                         Microsoft Entra ID
                         ┌───────────────┐
                         │ Authentication│
                         │ Authorization │
                         └───────┬───────┘
                                 │
                    OIDC + OAuth 2.0
                                 │
                                 ↓
                        Angular Frontend
                         App Registration
                                 │
                    ┌────────────┴────────────┐
                    │                         │
                 ID Token                Access Token
                 (OIDC)                  (OAuth 2.0)
                    │                         │
                    ↓                         ↓
              Know the user             .NET API
                                       Backend API
```

### What is configured where?

| Configuration | Purpose |
|---|---|
| **Redirect URI** | OIDC login callback |
| `openid` scope | Enables OIDC authentication |
| `profile`, `email` | User information |
| **Expose an API → Scope** | OAuth API permission |
| **API Permissions** | Frontend requests permission to API |
| **ID Token** | Identifies authenticated user |
| **Access Token** | Accesses protected API |


-----------

### 1. Simple architecture first

Suppose we have:

```text
Angular Frontend
       ↓
.NET Core API
       ↓
Enterprise Identity Server
       ↓
Microsoft Entra ID
```

But the actual login flow is slightly different.

The **Identity Server** acts as the central authentication layer for the company's applications.

```text
                    ┌─────────────────────┐
                    │ Microsoft Entra ID   │
                    │                     │
                    │ User Directory      │
                    └──────────┬──────────┘
                               │
                         Authentication
                               │
                               ↓
                    ┌─────────────────────┐
                    │ Enterprise Identity │
                    │ Server              │
                    │                     │
                    │ OAuth 2.0 / OIDC    │
                    └──────────┬──────────┘
                               │
                         ID / Access Token
                               │
                               ↓
                    ┌─────────────────────┐
                    │ Angular Frontend    │
                    └──────────┬──────────┘
                               │
                         Access Token
                               │
                               ↓
                    ┌─────────────────────┐
                    │ .NET Core API       │
                    └─────────────────────┘
```

---

### 2. Why would an enterprise have its own Identity Server?

This is the important interview point.

Instead of every application directly implementing authentication against different identity providers:

```text
App 1 → Entra ID
App 2 → Google
App 3 → AD
App 4 → another identity system
```

the company can have a **central Identity Server**.

Then:

```text
Application
     ↓
Company Identity Server
     ↓
Different Identity Providers
```

The Identity Server becomes a **central authentication layer**.

It can handle:

- OAuth 2.0
- OpenID Connect
- Token issuance
- Token validation
- Client/application registration
- Scopes
- Roles/claims
- Federation with external Identity Providers

---

## 3. Complete Angular + .NET + Identity Server + Entra flow

Let's take a real example.

You have:

```text
Angular
   +
.NET Core API
   +
Enterprise Identity Server
   +
Microsoft Entra ID
```

### Step 1 — User opens Angular

```text
User
  ↓
Angular Application
```

Angular sees:

> "User is not authenticated."

So Angular redirects the user to the **Identity Server**.

```text
User
 ↓
Angular
 ↓
Identity Server
```

---

### 4. Identity Server decides how to authenticate the user

The Identity Server may know that the company uses Microsoft Entra ID.

So:

```text
Angular
   ↓
Identity Server
   ↓
Microsoft Entra ID
```

The user is redirected to Entra ID.

---

## 5. User logs in with Entra ID

```text
User
 ↓
Microsoft Entra ID
 ↓
Username/password / MFA / Conditional Access
 ↓
Authentication successful
```

Entra ID now knows:

> "This user is Swapnil."

Entra sends the authentication result back to the **Identity Server**.

---

## 6. Identity Server creates/returns tokens

This is where the enterprise architecture becomes useful.

The Identity Server can establish the application's OAuth/OIDC session and issue tokens according to the company's application/API configuration.

Conceptually:

```text
Entra ID
   ↓
Authentication result
   ↓
Identity Server
   ↓
ID Token / Access Token
```

The important idea is:

> **Entra ID proves the user's identity, while the enterprise Identity Server acts as the central OAuth/OIDC layer for the company's applications and APIs.**

---

## 7. Angular receives the authentication result

Angular now knows the user is authenticated.

```text
Identity Server
      ↓
Angular
```

Angular can maintain the user's authenticated session and use the **access token** when calling APIs.

---

## 8. Angular calls .NET Core API

```text
Angular
   |
   | Authorization: Bearer <Access Token>
   ↓
.NET Core API
```

Example:

```http
GET /api/customers

Authorization: Bearer eyJhbGciOi...
```

---

## 9. .NET API validates the access token

The API doesn't ask the user for username/password.

It validates the token.

```text
Angular
   |
   | Access Token
   ↓
.NET API
   |
   ├── Is signature valid?
   ├── Is token expired?
   ├── Is issuer trusted?
   ├── Is audience my API?
   ├── Does user have required scope?
   └── Does user have required role?
```

If valid:

```text
200 OK
```

If token is missing/invalid:

```text
401 Unauthorized
```

If authenticated but doesn't have permission:

```text
403 Forbidden
```

---

## 10. The complete interview diagram

This is the diagram I recommend you memorize:

```text
                         ┌───────────────────────┐
                         │ Microsoft Entra ID    │
                         │                       │
                         │ User Authentication   │
                         │ MFA / Policies        │
                         └───────────┬───────────┘
                                     │
                              Authentication
                                     │
                                     ↓
                         ┌───────────────────────┐
                         │ Enterprise Identity   │
                         │ Server                │
                         │                       │
                         │ OAuth 2.0 / OIDC      │
                         │ Claims / Roles        │
                         │ Scopes                │
                         └───────────┬───────────┘
                                     │
                              Token / Session
                                     │
                                     ↓
                         ┌───────────────────────┐
                         │ Angular Frontend      │
                         │                       │
                         │ Client Application    │
                         └───────────┬───────────┘
                                     │
                              Access Token
                                     │
                                     ↓
                         ┌───────────────────────┐
                         │ .NET Core Web API     │
                         │                       │
                         │ JWT Validation        │
                         │ Authorization         │
                         └───────────┬───────────┘
                                     │
                                     ↓
                              Business Logic
```

---

## 11. Where does OAuth 2.0 fit?

This is where you should be very clear in an interview.

### OIDC

Used for:

> **"Who is this user?"**

```text
User
 ↓
Identity Server
 ↓
Entra ID
 ↓
Authentication
 ↓
ID Token
```

### OAuth 2.0

Used for:

> **"What API/resource can this application access?"**

```text
Angular
 ↓
Access Token
 ↓
.NET API
 ↓
Validate authorization
```

So:

```text
              OAuth 2.0
                 │
        ┌────────┴────────┐
        │                 │
   Authorization      Access Token
        │                 │
        ↓                 ↓
    API access       .NET API
```

And:

```text
          OpenID Connect
                 │
                 ↓
           Authentication
                 │
                 ↓
              ID Token
                 │
                 ↓
          User information
```

---

## 12. What is the relationship between Entra ID and Identity Server?

This is probably the part you're most interested in.

Think of it like:

```text
Entra ID
   =
Identity Provider
   =
"Prove who the user is"
```

And:

```text
Enterprise Identity Server
   =
Central authentication / OAuth-OIDC layer
   =
"Manage authentication and access for our applications"
```

The Identity Server can **federate** with Entra ID.

Meaning:

> The Identity Server trusts Entra ID to authenticate the user.

So:

```text
Identity Server
      ↓
"I need to authenticate this user"
      ↓
Entra ID
      ↓
"User is valid"
      ↓
Identity Server
```

---

## 13. What about multiple applications?

This is where enterprise Identity Server becomes very useful.

Imagine Civica has:

```text
                 Identity Server
                       │
        ┌──────────────┼──────────────┐
        ↓              ↓              ↓
   Angular App     Angular App     Mobile App
        │              │              │
        ↓              ↓              ↓
      API 1          API 2           API 3
```

All applications can use the same central identity system.

The user doesn't need a completely separate authentication implementation for every application.

---

## 14. Where do App Registration and Client ID fit?

Each application is normally registered with the identity system.

For example:

```text
Identity Server
      │
      ├── Angular App
      │      Client ID = angular-client
      │
      ├── API
      │      Client/API ID = api-client
      │
      └── Other App
             Client ID = mobile-client
```

The Angular application says:

> "I am `angular-client`."

The Identity Server knows:

> "This client is allowed to request these scopes."

Example:

```text
angular-client
      ↓
Allowed scopes
      ↓
api.read
api.write
```

> In an enterprise setup, our Identity Server can act as a central OAuth 2.0 and OpenID Connect layer. It can federate with Microsoft Entra ID for user authentication. Entra ID authenticates the user, while the Identity Server applies application-specific clients, scopes, roles and claims and manages the token flow for our applications and APIs

---
