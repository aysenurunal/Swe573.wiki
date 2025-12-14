# Software Requirements Specification (SRS)

**Project:** The Hive – Community-Oriented Service Exchange Platform   
**Date:** 2025-11-09    

---

## 1. Introduction

### 1.1 Purpose
This SRS defines all functional and non-functional requirements for *The Hive*, a web-based platform enabling reciprocal service exchange using a TimeBank model. It is intended for project stakeholders, designers, developers, system maintainers, and academic evaluators.

### 1.2 Scope
The system allows users to:
- Create service Offers and Needs
- Search using semantic interpretation of user queries
- Initiate service exchanges ("Handshakes")
- Earn and spend TimeBank hours instead of money
- Communicate through messaging
- Submit ratings after each completed service
- Participate in community forums

Administrators:
- Moderate disputes and resolve service conflicts
- Manage user access (ban, hide, suspend)
- Remove inappropriate ratings or content
- Monitor system health and fairness

The platform does **not** handle any financial transactions.

### 1.3 Definitions

| Term | Meaning |
|------|--------|
| Offer | A service a user is willing to provide. |
| Need | A service a user requests from others. |
| TimeBank | Currency in hours earned and spent through service exchange. |
| Handshake | Mutual confirmation to perform a service. |
| Semantic Search | Search that detects meaning relationships, synonyms, and spelling variations. |
| Province-level Location | Only the province is shown until a handshake is confirmed. |

### 1.4 References
- IEEE Std 830-1998 Software Requirements Specification Standard  
- GDPR / KVKK Data Privacy Regulations  
- Wikidata API Knowledge Graph Search Documentation  
- WCAG 2.1 Accessibility Guidance  

### 1.5 Overview
Section 2 describes high-level context and user roles.  
Section 3 lists functional and non-functional requirements in detail.  
Appendices contain glossaries and supporting notes.

---

## 2. Overall Description

### 2.1 Product Perspective
The Hive is a standalone web application composed of:
- Web UI (frontend)
- REST API backend
- Real-time messaging component
- Relational database
- Semantic search API integration
- Admin moderation dashboard

### 2.2 Product Functions
Key system capabilities:
- User registration and authentication
- Profile management and identity signaling
- Creating and modifying service postings
- Semantic search with fallback recommendations
- Real-time messaging
- Service confirmation (handshake)
- TimeBank accounting
- Rating after service completion
- Admin control over disputes and user activity

### 2.3 User Characteristics

| User | Characteristics | Skill Level |
|------|----------------|------------|
| Standard User | Offers and requests help, communicates, rates others | Basic digital literacy |
| Administrator | Moderates disputes, removes content, controls access | Intermediate technical proficiency |

### 2.4 Constraints
- TimeBank tracks **whole hours only**.
- Maximum TimeBank balance = **10 hours**.
- Only **province-level** location is visible until handshake.
- No user-to-user blocking; only admin can suspend visibility.
- The system shall comply with GDPR/KVKK data rules.

### 2.5 Assumptions and Dependencies
- Users have internet access.
- Semantic search depends on Wikidata API availability.
- Messaging depends on persistent connection capability (WebSockets).

---

## 3. Specific Requirements

### 3.1 Functional Requirements

#### 3.1.1 User Accounts
- **FR1** The system shall display the Login Page on startup.
- **FR2** Users shall authenticate using email and password.
- **FR3** The system shall display an error when credentials are invalid.
- **FR4** A link shall be provided to the Registration Page from the Login Page.
- **FR5** Registration shall require email and password entered twice.
- **FR6** The system shall validate password confirmation before account creation.
- **FR7** Upon registration, the system shall create a new user profile.
- **FR8** The system shall assign new users **3 TimeBank hours** automatically.
- **FR9** After successful login, the system shall redirect users to the Main Page.

#### 3.1.2 Profile and Identity
- **FR10** The system shall display a Profile Page with user information.
- **FR11** The Profile Page shall show: profile photo, rating, TimeBank balance, and interest fields.
- **FR12** The system shall allow users to modify interest fields and profile photo.
- **FR13** TimeBank balance shall be displayed as: *“TimeBank Balance: X Hours”*.
- **FR14** The system shall allow users to view past service history and rating history.

#### 3.1.3 Posting Services (Offers and Needs)
- **FR15** Users shall be able to create service posts (Offers and Needs).
- **FR16** Service posts shall include: title, description, tags, service type (online/in-person), and province.
- **FR17** Users may optionally add an expiration date to posts.
- **FR18** Service posts shall be visible publicly.
- **FR19** Users shall be able to edit and delete their own posts.
- **FR20** The system shall automatically deactivate expired posts.

#### 3.1.4 Offer Browsing and Main Feed
- **FR21** The Main Page shall display a search panel.
- **FR22** Users shall be able to filter by tags, keywords, and province.
- **FR23** The main feed shall display Offer cards.
- **FR24** Each Offer card shall be clickable and redirect to Offer Detail Page.
- **FR25** Continuous scrolling (lazy loading) shall be supported in the feed.

#### 3.1.5 Semantic Search
- **FR26** The system shall perform semantic search using Wikidata.
- **FR27** The system shall recognize misspellings and synonyms.
- **FR28** When appropriate, the system shall suggest *“Did you mean X?”*
- **FR29** When no exact match is found, related recommendations shall be displayed.

#### 3.1.6 Offer Detail Page
- **FR30** The system shall show full service details.
- **FR31** The system shall provide a **Message** button to contact the service provider.
- **FR32** The system shall provide a **Handshake** button to request service.
- **FR33** The system shall display TimeBank cost in **whole hours only**.
- **FR34** Prior to handshake, the location shall be shown only at province-level.

#### 3.1.7 Messaging
- **FR35** The system shall support real-time messaging.
- **FR36** The system shall store message history.
- **FR37** Users shall negotiate service terms within messaging.
- **FR38** The system shall prevent abusive, illegal, or spam messages.

#### 3.1.8 Handshake and Service Exchange
- **FR39** Users shall initiate service exchange through a Handshake.
- **FR40** The system shall notify the receiving user of handshake requests.
- **FR41** Handshake records shall be stored and associated with specific service listings.

#### 3.1.9 TimeBank Transactions
- **FR42** The system shall adjust TimeBank balances upon service completion.
- **FR43** If both users confirm completion before 24 hours, transaction finalizes immediately.
- **FR44** If no dispute occurs within 24 hours, transaction finalizes automatically.
- **FR45** If a dispute occurs, the transaction shall be routed to admin review.
- **FR46** The TimeBank balance shall never exceed **10 hours**. Excess earns shall be blocked until spending.

#### 3.1.10 Ratings
- **FR47** Both users shall be able to rate each other following transaction completion.
- **FR48** Rating scale shall be **1 to 5** stars.
- **FR49** Ratings shall not influence TimeBank limits.
- **FR50** The system shall allow the admin to remove inappropriate ratings.

#### 3.1.11 Forum
- **FR51** The system shall provide a multi-thread community forum.
- **FR52** Users shall create posts and reply to discussions.

#### 3.1.12 Favorites
- **FR53** Users shall be able to mark Offers as favorites.
- **FR54** The system shall provide a Favorites Page listing stored favorites.

#### 3.1.13 Administration
- **FR55** The system shall provide an Admin Panel for moderation.
- **FR56** Admins shall view user balances, transaction history, and rating history.
- **FR57** Admins shall hide, suspend, or ban user accounts when necessary.
- **FR58** Admins shall mediate disputes and finalize disputed transactions.
- **FR59** Admins shall remove inappropriate forum posts.

---

## 3.3 Non-Functional Requirements

| Category | Requirement |
|---------|-------------|
| Performance | Search results shall be returned ≤ 3 seconds. |
| Messaging | Messages shall have ≤ 1 second latency. |
| Security | Passwords shall be hashed; all communication via HTTPS. |
| Privacy | System shall comply with GDPR and KVKK. |
| Usability | UI shall follow WCAG 2.1 AA accessibility. |
| Reliability | System uptime ≥ 99%. |
| Maintainability | Source code shall be modular and documented. |
| Scalability | System shall allow load scaling for increased users. |

---

# Additional System Requirements – Community Moderation, Safety, and Content Ownership

**Project:** The Hive – Community-Oriented Service Exchange Platform  
**Date:** 2025-11-14 

**Scope:**  
This document extends the original Software Requirements Specification (SRS) by defining additional functional and non-functional requirements related to community interaction, user safety, moderation mechanisms, content ownership, and administrative enforcement.

---

## 3.2 Extended Functional Requirements

---

### 3.2.1 Community Forum (Public)

FR60 The system shall provide a publicly accessible community forum visible to all registered users.

FR61 Forum posts shall be organized into discussion threads.

FR62 Users shall be able to create new forum threads.

FR63 Users shall be able to reply to existing forum threads.

FR64 Forum content shall be accessible independently of service handshakes.

FR65 The system shall display the author, timestamp, and content for each forum post.

FR66 Banned users shall not be able to create or reply to forum posts.

---

### 3.2.2 User Blocking

FR67 The system shall allow users to block other users.

FR68 When User A blocks User B, messaging between User A and User B shall be disabled.

FR69 Blocked users shall not be able to initiate new messages to the blocking user.

FR70 Existing message history shall remain visible to the blocking user.

FR71 Blocking shall not remove service history or TimeBank transaction records.

FR72 Blocking shall not affect public forum visibility unless actioned by an administrator.

---

### 3.2.3 User Reporting

FR73 The system shall allow users to report other users to administrators.

FR74 Reports shall include a selectable reason and an optional free-text explanation.

FR75 Reports may be submitted from user profiles, private messages, or forum posts.

FR76 The system shall store reports with reporter ID, reported user ID, timestamp, and report reason.

FR77 Reporting a user shall not automatically block the reported user.

---

### 3.2.4 Administrative Moderation & Enforcement

FR78 The system shall support an Admin user role distinct from standard users.

FR79 Admin users shall be able to view all submitted user reports.

FR80 Admins shall be able to ban user accounts.

FR81 Banned users shall be prevented from logging into the system.

FR82 Content created by banned users may be hidden but preserved for audit purposes.

FR83 Admins shall be able to unban user accounts.

FR84 All admin actions shall be logged with timestamp and admin identifier.

FR85 Admins shall be able to suspend user visibility without permanently banning accounts.

FR86 Admins shall be able to disable messaging privileges for specific users.

---

### 3.2.5 Content Ownership: Edit & Delete Permissions

#### Forum Post Ownership

FR87 The system shall allow users to edit their own forum posts.

FR88 The system shall allow users to delete their own forum posts.

FR89 Users shall not be able to edit or delete forum posts created by other users.

FR90 Deleted forum posts shall be hidden from public view.

FR91 Admin users shall retain the ability to remove any forum post regardless of ownership.

---

#### Offer and Need Ownership

FR92 The system shall allow users to edit their own Offer posts.

FR93 The system shall allow users to delete their own Offer posts.

FR94 The system shall allow users to edit their own Need posts.

FR95 The system shall allow users to delete their own Need posts.

FR96 Users shall not be able to edit or delete Offers or Needs created by other users.

FR97 Editing or deleting a post shall require authentication and ownership verification.

FR98 Deleted Offers and Needs shall not appear in public listings or search results.

FR99 Editing a post shall update the post’s last-modified timestamp.

---

#### Administrative Overrides

FR100 Admin users shall be able to edit or delete any forum post, Offer, or Need.

FR101 All admin content removal actions shall be logged with timestamp, content identifier, and admin identifier.

FR102 Content removed by admins shall be preserved internally for audit and legal compliance when required.

---

## 3.4 Additional Non-Functional Requirements

| Category        | Requirement |
|-----------------|-------------|
| Moderation      | All moderation and enforcement actions shall be auditable. |
| Security        | Only Admin users shall have access to banning and moderation controls. |
| Privacy         | Reporter identity shall not be disclosed to reported users. |
| Reliability     | Blocking and banning rules shall be enforced consistently across messaging, forum, and service modules. |
| Maintainability | Moderation and ownership controls shall be implemented as modular components. |
| Usability       | Blocking, reporting, editing, and deletion actions shall require no more than two user interactions. |

---

## 4. Appendices

- Blocking is a **user-level safety mechanism**, not a punitive action.
- Reporting serves as an **escalation mechanism** to administrators.
- Content ownership determines edit and delete permissions for users.
- Administrative authority overrides ownership when moderation or legal compliance is required.
- Community forum participation is independent from service exchange workflows.


### 4.1 Glossary
All terminology matches Section 1.3.

### 4.2 Supporting Information
Wireframes may be stored in `/docs/wireframes/`.
