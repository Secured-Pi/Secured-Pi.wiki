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
Difficulty is estimated on 1 - 5 scale, 5 = the hardest
### As a user, I want:
* to have facial-recognition enabled lock (5)
* password-protected interface (2)
* ability to unlock manually (2)
* log of all entries/attempts (3)
* ability to manage several locks and see info about them on one page (2)
* ability to control who has access to my locks (3)
* ability to update pictures on file (2)
* ability to replace my hardware easily (4)

stretch goal:
* mobile-friendly app (3)
* ability to activate the lock in the way that it can process the photo/video for validation (5)

### As a developer, I want:
* use TDD (5)
* to use a framework that provides tools to develop a secure and flexible application (Django)(5)
* develop a REST api that Raspberry Pi can communicate with (5)
* to have automatic provisioning of Raspberry Pi (ansible playbook for Rasp Pi) (5)
* to have backend database to store user and hardware information (PostgreSQL) (3)
* to host my application on a highly customizable and affordable server (AWS) (3)
* one-command deployment (ansible playbook) (3)
* write DRY code with appropriate comments/doc-strings/commit messages so it's easy for the collaborators (3)
* use openCV library for facial recognition (5, mainly for the installation)
* establish communication between the lock(Raspberry Pi) and the server (5)
* establish communication between Raspberry Pi and webcam (5)

stretch goal:
* use Amazon Echo in order to communicate with the app
 
