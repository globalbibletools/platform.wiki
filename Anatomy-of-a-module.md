# Modules
Modules are the primary way we organize our system.

* **Common purpose:** Modules are organized around a common purpose (e.g. Access Control, Users, Languages, etc).
* **Organization:** Modules should own as much as possible without creating confusion. Pushing components and server actions out of the app router and into modules makes them easier to reuse and find.
* **Medium coupling:** We tolerate coupling between modules to reduce complexity. It's a short term trade off we are making for development speed.
  * **Mutation ownership:** Modules are responsible for all changes to the tables they own. Modules should not write to tables in other modules.
  * **Query overlaps:** Modules can query other tables to power front-end views. This eliminates the need for data duplication in order to preserve stricter boundaries and looser coupling. Note that if a model needs information from another module to make decisions, it should use the model rather than a custom database query.

# Folder Structure
```
/src/modules/[module-name]/
  models/
  data-access/
  actions/
```

## Models

Everything begins with the model because it describes the logic of the system.

* **Isolation:** The model should be isolated from the rest of the system. It should not care how it is persisted, or how it is presented to the user, just what changes are allowed to the data.
* **Readonly properties:** The model should describe all of it's data as a private `props` property on the class, and expose it's data through readonly getters.
* **Mutate in methods:** Updates to the model should happen through methods, where validation can take place. This is preferable to setter methods where a function call and possible exception are hidden from the programmer.
* **Unit test:** Update methods on the model should be unit tested.

## Data Access

We use the Repository Pattern to load and persist our models.

* **Simple objects:** Repositories have no state, so they should be defined as an interface and a simple object that implements it, rather than a class.
* **Loading models:** Use `find*` methods to load domain objects from the database
* **Committing models:** Use the `commit` method to save the domain object to the database
* **Hide database model:** Database data should only leave and enter the repository through a domain model. The database model stays within the repository.
* **No automated tests:** At present we don't test our database access code with automated tests.

## Server Actions

Server actions are the primary way the site handles updates from users.

* **Logging:** Server actions should use `serverActionLogger` with the name of the function. This logs the action to the log stream, and associates all logs within the action together for easier debugging.
* **Request validation:** Server actions should use a zod schema with `parseForm` to validate the request body. If coming from a form, the error response should have validation information to populate the form errors.
* **Authoization:** Server actions should use `verifySession` and `verifyAction` to confirm the user has permissions to perform the action before proceeding.
* **Delegate business logic:** All logic should be run through a model loaded by a repository. The server action itself is just the glue that connects the request to the logic.
* **Errors:** Use `handleError` to create an error response for common errors. Unique errors that need to be returned to the user (as opposed to treating them as unknown errors) need to be handled in the action.

