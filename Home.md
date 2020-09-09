# Oviatt Assistant 

![](https://upload.wikimedia.org/wikipedia/commons/thumb/4/4e/CSU_Northridge_logo.svg/1280px-CSU_Northridge_logo.svg.png)


## Overview
The Oviatt Research Assistant web application is being developed as an external layer that expands upon the Oviatt Library OneSearch service, with an emphasis on improving relevancy in search results by measuring user search behavior and other user telemetry. Additionally, the Oviatt Research Assistant will unify multiple sources of research data via various Research API's and web scraping other research search engines, while providing their results all in one centralized search engine.

---

### General Specifications / Required Features
* User accounts / User database
* Search history
* Search metrics, most frequently search terms, etc..
* User search favorites
* Search recommendations based on history
* Search recommendations based on other user activity
* Multiple search engine sources

---

### Possible Features
* Citation generator
* Library Genesis links for Research Articles (check legality)
* User chat/forums (?)

---

### Technical Todo-List (Preliminary)
* **Front-end Design** 
  1. Main-page/search bar front-end
  2. User login/user registration front-end
  3. User home-page front-end (search history/metrics/favorites/recommendations)
* **Database Work**
  1. Discuss/plan table schema (as it relates to back-end services)
  2. Make both dev/prod databases
  3. Possible MySQL performance tweaks needed
* **Search Back-end**
  1. Discuss implementation details
* **User Back-end**
  1. General registration/login API
  2. Email verification for registration (token based?)
  3. Build API's for favorites/recommendations
  4. Build API's for search history
* **Search Engine Relevancy Generation (ML Based)**
  1. Discuss implementation details
 