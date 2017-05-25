## 1
* **Situation:** Database design.
* **Task:** Design database that will allow to implement business requirements.
* **Action:** Requirements analysis, designing database model, writing script that creates database.
* **Result:** Designed database allows comfortably implement requirements.    

## 2
* **Situation:** Data access layer.
* **Task:** Implement layer that will encapsulate manipulation with database context.
* **Action:** Implemented Repository and UnitOfWork patterns.
* **Result:** DA layer implements CRUD operations and some necessary information selection.

## 3
* **Situation:** Application authentication.
* **Task:** Create safety authentication.
* **Action:** MD5CryptoServiceProvider was used for hashing passwords in database.
* **Result:** There are only hashed passwords in database.

## 4
* **Situation:** Application architecture.
* **Task:** Create architecture that will separate business logic and data access from UI.
* **Action:** Was used default for MVC application - MVVM design pattern.
* **Result:** Application has scalable architecture and object-oriented design.

## 5
* **Situation:** Application graphic user interface.
* **Task:** Develop simple and understandable GUI.
* **Action:** Was used default, user known WPF controls. Also were used tab control to decrease controls quantity on each view.
* **Result:** Application has simple, user-friendly GUI.