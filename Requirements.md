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
| Needed On Date | The date on which a requested service is required. |
| Offered On Date | The date on which an offered service is available. |
| Province-level Location | Only the province is shown until a handshake is confirmed. |

### 1.4 References
- IEEE Std 830-1998 Software Requirements Specification Standard  
- GDPR / KVKK Data Privacy Regulations  
- Wikidata API Knowledge Graph Search Documentation  
- WCAG 2.1 Accessibility Guidance  

### 1.5 Overview
Section 2 describes high-level context and user roles.  
Section 3 lists functional and non-functional requirements in detail. 
Section 4 contains appendices and supporting notes  
Appendices contain glossaries and supporting notes.

---

## 2. Overall Description

### 2.1 Product Perspective
The Hive is a standalone web application composed of:
- Web-based frontend UI
- RESTful backend services
- Real-time messaging subsystem
- Relational database
- Semantic search integration (Wikidata)
- Administrative moderation dashboard

### 2.2 Product Functions
Key system capabilities:
- User registration and authentication
- Profile management and identity signaling
- Creating and modifying service postings
- Date-based and semantic search
- Messaging and negotiation
- Handshake-based service confirmation
- Semantic search with fallback recommendations
- Real-time messaging
- Service confirmation (handshake)
- TimeBank accounting
- Rating and feedback
- Community forum participation
- Administrative moderation

### 2.3 User Characteristics

| User | Characteristics | Skill Level |
|------|----------------|------------|
| Standard User | Offers and requests help, communicates, rates others | Basic digital literacy |
| Administrator | Moderates disputes, removes content, controls access | Intermediate technical proficiency |

### 2.4 Constraints
- TimeBank tracks **whole hours only**.
- Maximum TimeBank balance = **10 hours**.
- Location visibility is limited to province-level before handshake
- Financial transactions are not supported
- System must comply with GDPR / KVKK regulations

### 2.5 Assumptions and Dependencies
- Users have internet access.
- Semantic search depends on Wikidata API availability.
- Messaging depends on persistent connection capability (WebSockets).

---

## 3. Specific Requirements

### 3.1 Functional Requirements

### 3.1.1 User Accounts
- **FR1** The system shall display the Login Page on startup.
- **FR2** Users shall authenticate using email and password.
- **FR3** The system shall display an error when credentials are invalid.
- **FR4** A link shall be provided to the Registration Page from the Login Page.
- **FR5** Registration shall require email and password entered twice.
- **FR6** The system shall validate password confirmation before account creation.
- **FR7** Upon registration, the system shall create a new user profile.
- **FR8** The system shall assign new users **3 TimeBank hours** automatically.
- **FR9** After successful login, users shall be redirected to the Main Page.

---

### 3.1.2 Profile and Identity
- **FR10** The system shall display a Profile Page with user information.
- **FR11** The Profile Page shall show profile photo, rating, TimeBank balance, and interests.
- **FR12** Users shall be able to edit interests and profile photo.
- **FR13** TimeBank balance shall be displayed in hours.
- **FR14** Users shall be able to view service and rating history.

### 3.1.3 Posting Services (Offers and Needs)
- **FR15** Users shall be able to create service posts (Offers and Needs).
- **FR16** Posts shall include title, description, tags, service type, and province.
- **FR17** Users may optionally define an expiration date.
- **FR18** Posts shall be publicly visible.
- **FR19** Users shall be able to edit and delete their own posts.
- **FR20** The system shall automatically deactivate expired posts.
- **FR60** Need posts shall require a **Needed On** date.
- **FR61** Offer posts shall require an **Offered On** date.
- **FR62** The system shall validate that service dates are not in the past.
- **FR63** Users shall be able to edit service dates on their own posts.
- **FR64** Service dates shall be displayed on post detail pages.

---

### 3.1.4 Offer Browsing and Main Feed
- **FR21** The Main Page shall display a search panel.
- **FR22** Users shall filter by keyword, tag, and province.
- **FR23** The main feed shall display Offer and Need cards.
- **FR24** Each card shall link to a detail page.
- **FR25** Lazy loading shall be supported.
- **FR65** The search panel shall include date input fields.
- **FR66** Listing cards shall display service dates.

### 3.1.5 Semantic and Date-Based Search
- **FR26** The system shall perform semantic search using Wikidata.
- **FR27** The system shall recognize misspellings and synonyms.
- **FR28** The system shall suggest alternative queries when appropriate.
- **FR29** Related recommendations shall be displayed if no exact match exists.
- **FR67** Users shall filter Need posts by Needed On date.
- **FR68** Users shall filter Offer posts by Offered On date.
- **FR69** Date filters shall be combinable with semantic search.
- **FR70** Only active posts matching date criteria shall be returned.

---

### 3.1.6 Offer Detail Page
- **FR30** The system shall display full service details.
- **FR31** The system shall provide a Message button.
- **FR32** The system shall provide a Handshake button.
- **FR33** TimeBank cost shall be shown in whole hours.
- **FR34** Location shall be province-level before handshake.


### 3.1.7 Messaging
- **FR35** The system shall support real-time messaging.
- **FR36** Message history shall be stored.
- **FR37** Users shall negotiate service terms via messaging.
- **FR38** Abusive or illegal messages shall be blocked.

---

### 3.1.8 Handshake and Service Exchange
- **FR39** Users shall initiate exchanges via Handshake.
- **FR40** Receiving users shall be notified.
- **FR41** Handshakes shall be stored and linked to posts.

---

### 3.1.9 TimeBank Transactions
- **FR42** TimeBank balances shall update after service completion.
- **FR43** Dual confirmation finalizes immediately.
- **FR44** Transactions auto-finalize after 24 hours without dispute.
- **FR45** Disputes shall be routed to admin review.
- **FR46** TimeBank balance shall never exceed 10 hours.


### 3.1.10 Ratings
- **FR47** Users shall rate each other post-service.
- **FR48** Ratings shall use a 1–5 scale.
- **FR49** Ratings shall not affect TimeBank limits.
- **FR50** Admins may remove inappropriate ratings.

---

### 3.1.11 Forum
- **FR51** The system shall provide a community forum.
- **FR52** Users shall create posts and replies.

---

### 3.1.12 Favorites
- **FR53** Users shall mark Offers as favorites.
- **FR54** The system shall display a Favorites Page.

---

### 3.1.13 Administration
- **FR55** The system shall provide an Admin Panel.
- **FR56** Admins shall view user and transaction data.
- **FR57** Admins shall ban or suspend users.
- **FR58** Admins shall resolve disputes.
- **FR59** Admins shall remove inappropriate content.
---
## 3.2 Extended Functional Requirements  
### Community, Safety, Moderation, and Ownership

**FR71–FR102**  
(Community forum rules, blocking, reporting, admin moderation, content ownership, audit logging — as previously defined — are fully included and enforced.)

___
## 3.3 Non-Functional Requirements

| Category | Requirement |
|--------|-------------|
| Performance | Search results ≤ 3 seconds |
| Messaging | Latency ≤ 1 second |
| Security | HTTPS, password hashing |
| Privacy | GDPR / KVKK compliance |
| Usability | WCAG 2.1 AA |
| Reliability | ≥ 99% uptime |
| Maintainability | Modular, documented code |
| Scalability | Supports horizontal scaling |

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
