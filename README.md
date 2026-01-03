# Lab 23 — HomeBase, Baseball API, Conditional Access, and Access Reviews  
## SimplifyDeep / ConnectDeep / Plain Language Lab Write-Up

---

## Purpose of This Lab

This lab models how a Microsoft Entra ID tenant grows over time as security and governance requirements increase.

We started with:
- Users
- An application users sign into (HomeBase)
- An API that application needs to access (Baseball API)

We then layered in:
- Delegated access
- Conditional Access enforcement
- Identity Governance via Access Reviews

The goal was **not** to make the app work end-to-end, but to understand:
- *Where* access is defined
- *How* it is enforced
- *When* governance decisions take effect

---

## Actors in This Lab

- **Users**  
  Four regular users who need access to a sensitive API path

- **MET Security Group**  
  The control point for access (membership = eligibility)

- **HomeBase**  
  Application registration users sign into

- **Baseball API**  
  Custom API HomeBase wants to call using delegated access

- **Microsoft Entra ID**  
  The enforcement engine for identity, access, policy, and governance

---

## Phase 1 — Users and Group (Eligibility Layer)

### What we did
- Created four standard users
- Created a **Security Group** named `MET Security Group`
- Added the four users as members
- Assigned an **owner** to the group

### Why this matters
- Group membership is the **single eligibility switch**
- Everything downstream (apps, CA, APIs) keys off this group
- Ownership enables governance decisions later (Access Reviews)

**ConnectionDeep insight**  
> Identity Governance does not operate on apps directly.  
> It operates on *entitlements* — and groups are the cleanest entitlement boundary.

---

## Phase 2 — HomeBase Application (User Entry Point)

### What we did
- Created an **App Registration** named `HomeBase`
- Configured **Authentication**
  - Added a **Single Page Application** platform
  - Added a redirect URI (for sign-in flow definition)
- Verified **Enterprise Application** existed
- Set **Visible to users = Yes**
- Assigned **MET Security Group** to the Enterprise Application

### Why this matters
- App Registration defines *what the app is*
- Enterprise Application defines *who may use it*
- Visibility controls whether users see the tile
- Assignment scopes access to the group

**SimplifyDeep framing**  
> HomeBase does not grant access.  
> It only defines *where users may attempt access*.

---

## Phase 3 — Baseball API (Resource Being Protected)

### What we did
- Created an **App Registration** named `Baseball API`
- Went to **Expose an API**
- Defined an **Application ID URI**
- Created a **Delegated Scope**
  - Name: `access-baseball-api`
  - Consent: Users and admins
- Saved and enabled the scope

### Why this matters
- APIs do not accept calls by default
- Exposing a scope is the API saying:
  > “I am willing to be called, under these rules”

**ConnectionDeep insight**  
> Scopes live on the *resource*, not the caller.  
> HomeBase can only request what Baseball API explicitly exposes.

---

## Phase 4 — Connecting HomeBase to Baseball API (Delegated Access)

### What we did
- Used **Azure CLI** to add delegated permission:
  - HomeBase → Baseball API → delegated scope
- Granted **admin consent**
- Verified permission appeared under:
  - HomeBase → API Permissions

### Why CLI was required
- The portal did not reliably surface the custom API
- CLI directly modifies the App Registration permission manifest
- This is common in real environments

**SimplifyDeep framing**  
> API permissions declare *intent*.  
> Consent turns intent into *authority*.

---

## Phase 5 — Conditional Access (Enforcement Layer)

### What we did
- Created a Conditional Access policy:
  - **Users**: MET Security Group
  - **Target app**: HomeBase
  - **Condition**: Device platform
    - Include: Windows, macOS
    - Exclude: iOS, Android
  - **Grant control**: Block access
- Enabled the policy

### What we observed
- Users could still authenticate
- Access to HomeBase was blocked at the app boundary
- Sign-in logs showed:
  - Policy evaluated
  - Policy applied only when conditions matched
  - Multiple log entries per user action

### Why this matters
- Conditional Access does **not** block sign-in globally
- It blocks **access to a specific resource**
- Enforcement depends on:
  - Target resource
  - Conditions matching
  - Grant controls

**Key lesson**
> Authentication ≠ Authorization ≠ Enforcement  
> Conditional Access operates only at enforcement time.

---

## Phase 6 — Identity Governance (Access Reviews)

### What we did
- Created an **Access Review** targeting:
  - MET Security Group
- Reviewers:
  - Group owner
- Settings:
  - One-time review
  - Duration: 3 days
  - Auto-apply results: Yes
  - If no response: Remove access
  - Justification required
- Created and enabled the review

### Enacting the review
- Signed in as the **group owner**
- Approved 3 users
- Denied 1 user
- Verified results recorded in the review

### Important observation
- The denied user was **not immediately removed**
- Membership will change **only when the review completes**

### Why this matters
- Access Reviews are **batch governance controls**
- Decisions are collected first
- Enforcement happens at review completion
- This avoids mid-review access churn

**SimplifyDeep framing**
> Access Reviews do not enforce *immediately*.  
> They enforce *deliberately*.

---

## Final System Understanding

This lab demonstrated the full lifecycle:

1. **Eligibility** — Who *could* have access (groups)
2. **Entry point** — Where users sign in (HomeBase)
3. **Resource protection** — What may be accessed (Baseball API)
4. **Enforcement** — Under what conditions access is allowed (Conditional Access)
5. **Governance** — Who should keep access over time (Access Reviews)

Nothing here is magic.
Nothing here is inferred.
Everything is explicitly defined, evaluated, and enforced by Microsoft Entra ID.

---

## Key Takeaway

> When access feels confusing, it is almost always because  
> **eligibility, permission, enforcement, and governance are being conflated**.

This lab separated them — and that is why it finally makes sense.
