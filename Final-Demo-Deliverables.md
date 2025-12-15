# Final Project Demo Deliverable – The Hive

## 1. Demo Environment

This project will be demonstrated in a **local development environment** running on a personal machine. The application is executed using the Flask development server and accessed via a standard web browser. No external deployment or cloud hosting is required for the demo.

**Environment details:**
- Backend: Python 3.11, Flask framework
- Database: SQLite (local instance)
- ORM: SQLAlchemy
- Frontend: HTML, CSS, Jinja2 templates
- External services:
  - Wikidata API (semantic search)
  - OpenStreetMap / Nominatim (geocoding)

All data shown during the demo (users, offers, needs, messages) are stored locally and prepared in advance to ensure a smooth and reproducible demonstration.

---

## 2. Core Features Demonstrated

During the demo session, the following core functionalities will be presented:

### 2.1 User Authentication
- User registration and login
- Session-based authentication
- Access control for protected actions (posting, messaging, favoriting)

### 2.2 Creating Offers and Needs
- Users can create **Offer** posts (services they provide)
- Users can create **Need** posts (services they request)
- Each listing includes title, description, time requirement, and location
- Location data is geocoded and displayed on an interactive map

### 2.3 Semantic Search
- The search bar supports **semantic keyword expansion** using Wikidata
- Example: searching for `sport` returns listings such as *baseball coaching*
- This demonstrates integration with an external knowledge graph rather than simple string matching

### 2.4 Favorites and Personalization
- Users can favorite offers and needs
- Favorites are stored per user and reflected immediately in the UI

### 2.5 Messaging and Interaction
- Users can initiate conversations related to a specific listing
- Messaging respects user blocks and moderation rules
- Conversations preserve contextual information about the related offer or need

### 2.6 Location-Based Visualization
- Listings with valid coordinates are displayed on a map
- Map data is cached at creation time to avoid runtime delays
- Both Offers and Needs are visualized consistently

---

## 3. Demo Flow (Step-by-Step)

The demo will follow this structured flow:

1. Login with an existing user account  
2. View the main page with available Offers and Needs  
3. Perform a semantic search using a generic keyword  
4. Open a listing and inspect its details and map location  
5. Add a listing to favorites  
6. Initiate a message with the listing owner  
7. Briefly show profile and personal dashboard features  

This flow demonstrates both functional correctness and user experience continuity.

---

## 4. Technical Highlights

- Modular Flask route design
- Clear separation between business logic and presentation
- Defensive handling of external API failures
- Rate-limited and cached geocoding logic
- Semantic enrichment of search queries via Wikidata

All major components were implemented incrementally and tested throughout development.

---

## 5. Conclusion

This document demonstrates that *The Hive* is a fully functional, end-to-end web application ready for live demonstration. All critical user workflows operate reliably in a realistic demo environment, and the system is stable enough to support real user interaction during the final project presentation.
