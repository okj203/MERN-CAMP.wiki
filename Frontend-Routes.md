* Root 
  * App
    * NavBar
    * (main content)
    * footer

The routes listed below will render within main content.

* /
  * Splash
* /login
  * SessionForm 
* /signup
  * SignupForm
* /dashboard
  * moduleIndex
    * moduleIndexItem
    * ScheduleComponent
* /users/:userId
  * ProfileComponent
    * TeachersComponent
    * StudentsComponent
* /users/notes
  * NotesForm
* /modules/:moduleId
  * ModuleComponent
* /schedule
  * ImageUploadForm
* /pins/:pinID
  * PinShow
  