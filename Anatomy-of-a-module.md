# Folder Structure
```
/src/modules/[module-name]/
  models/
  data-access/
  actions/
```

## Models

Everything begins with the model because it describes the logic of the system. Here is how they work:

* **Isolation:** The model should be isolated from the rest of the system. It should not care how it is persisted, or how it is presented to the user, just what changes are allowed to the data.
* **Readonly properties:** The model should describe all of it's data as a private `props` property on the class, and expose it's data through readonly getters.
* **Mutate in methods:** Updates to the model should happen through methods, where validation can take place. This is preferable to setter methods where a function call and possible exception are hidden from the programmer.
* **Unit test:** Update methods on the model should be unit tested.

## Data Access

We use the Repository Pattern to load and persist our models. Here is how they work:

* **Simple objects:** Repositories have no state, so they should be defined as an interface and a simple object that implements it, rather than a class.
* **Loading models:** Use `find*` methods to load domain objects from the database
* **Committing models:** Use the `commit` method to save the domain object to the database
* **Hide database model:** Database data should only leave and enter the repository through a domain model. The database model stays within the repository.
* **No automated tests:** At present we don't test our database access code with automated tests.

## Server Actions

Server actions are the primary way the site handles updates from users. Here is how they work:

* **Logging:** Server actions should use `serverActionLogger` with the name of the function. This logs the action to the log stream, and associates all logs within the action together for easier debugging.
* **Request validation:** Server actions should use a zod schema with `parseForm` to validate the request body. If coming from a form, the error response should have validation information to populate the form errors.
* **Authoization:** Server actions should use `verifySession` and `verifyAction` to confirm the user has permissions to perform the action before proceeding.
* **Delegate business logic:** All logic should be run through a model loaded by a repository. The server action itself is just the glue that connects the request to the logic.
* **Errors:** Use `handleError` to create an error response for common errors. Unique errors that need to be returned to the user (as opposed to treating them as unknown errors) need to be handled in the action.

