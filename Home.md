Welcome to the Secured-Pi wiki!

## Git workflow
```
* Naming branch policy: <name(s) of the developer(s)>-<day of the week abbr>-<abbr description of work>
* Staging branch: <staging>
* PR policy: have others review and merge your PR; all PR's must be compared to <staging>
* Issues are handled through GitHub issues; when closing an issue, specify the PR that resolves the issue
* The deployment can be made from the <master> branch any time
```
## User stories
### As a user, I want:
* password-protected interface
* ability to unlock manually
* log of all entries/attempts
* ability to manage several locks and see info about them on one page
* ability to control who has access to my locks
* ability to update pictures on file
* ability to replace my hardware easily

stretch goal:
* mobile-friendly app
* ability to activate the lock in the way that it can process the photo/video for validation

### As a developer, I want:
* use TDD
* to use a framework that provides tools to develop a secure and flexible application (Django)
* develop a REST api that Raspberry Pi can communicate with
* to have automatic provisioning of Raspberry Pi (ansible playbook for Rasp Pi)
* to have backend database to store user and hardware information (PostgreSQL)
* to host my application on a highly customizable and affordable server (AWS)
* one-command deployment (ansible playbook)
* write DRY code with appropriate comments/doc-strings/commit messages so it's easy for the collaborators

stretch goal:
* use Amazon Echo in order to communicate with the app
 
