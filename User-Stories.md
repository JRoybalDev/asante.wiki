# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

#
## Projects

### Create Projects

* I want to be able to create new Projects.
  * When I'm on the `/new-project` page:
    * I can prepare and submit a new Project.

### Viewing Projects

* I want to be able to view a selection of my most recent Projects.
  * When I'm on the `/dashboard/:id` or `/profile/:id` page:
    * I can view the ten most recently posted Projects.
      * So that I can track which projects I am working on.

* I want to be able to view a specific Project and its associated Sections and Tasks.
  * When I'm on the `/projects/:id` page  of a project I created:
    * I can view the content of the Project, as well as the associated Sections and Tasks.
      * So that I can update the tasks, and the section they belong to.

### Updating Projects (TBD)

* I want to be able to edit my Projects by clicking an Edit button associated with the Project anywhere that Project appears.
  * When I'm on the `/dashboard`, `/projects/:id` pages:
    * I can click "Edit" to make permanent changes to Projects I have created.
      * So that I can fix any errors I make in my Projects or update deadlines as needed.

### Deleting Project (TBD)

* I want to be able to delete my Projects by clicking a Delete button associated with the Project anywhere that Project appears.
  * When I'm on the `/dashboard`, `/projects/:id` pages:
    * I can click "Delete" to permanently delete a Project I have created.
      * So that if a project can not be completed or has been completed, I can easily remove it.
#
## Sections

### Create Sections

* I want to be able to create new Sections in a Project.
  * When I'm on the `/projects/:id` page of a project I created:
    * I can add and name new Sections.

### Viewing Sections

* I want to be able to view Sections and their associated Tasks.
  * When I'm on the `/projects/:id` page of a project I created:
    * I can view the Sections within the Project.
    * I can view the associated Tasks.

### Updating Sections

* I want to be able to edit my Sections by clicking an Edit button associated with the Section.
  * When I'm on the `/projects/:id` page of a project I created
    * I can click "Edit" to make permanent changes to Sections in a project I created.
      * So that I can fix any errors I make in my Section.
    * I can move Sections to the desired position within the Project.
      * So that I can update the order of the section they belong to.

### Deleting Sections

* I want to be able to delete my Sections by clicking a Delete button associated with the Section.
  * When I'm on the `/projects/:id` page of a project I created:
    * I can click "Delete" to permanently delete a Section I have created.
      * So that if a Section was accidently created or is no longer needed, it can be removed.

#
## Tasks

### Create Tasks

* I want to be able to create new Tasks in a Section.
  * When I'm on the `/projects/:id` page of a project I created:
    * I can write and create a new Task in an existing Section.

### Viewing Tasks

* I want to be able to view Tasks for a Project.
  * When I'm on the `/projects/:id` page of a project I created:
    * I can view the Tasks associated with a Section in the Project.

### Updating Tasks

* I want to be able to edit my Tasks by clicking an Edit button associated with the Task.
  * When I'm on the `/projects/:id` page of a project I created:
    * I can click "Edit" to make permanent changes to a Task.
      * So that I can fix any errors I make in my Tasks or update them with new info.
    * I can move Tasks to the desired position within it's associated Section.
      * So that I can update the order of the Task within the Section belong to.
    * I can move Tasks to a different Section.
      * So that I can update the status of the Task depending on the names of the Sections.

### Deleting Tasks

* I want to be able to delete my Tasks by clicking a Delete button associated with the Task.
  * When I'm on the `/projects/:id` page of a project I created:
    * I can click a "Delete" to permanently delete a Task I have created.
      * So that if a Task was accidently created or is no longer needed, it can be removed.

#
## Profiles

### Viewing Profile

* I want to be able to visit a personal profile page created upon sign up.
  * When I'm on the `/dashboard/:id` or `/profile/:id` page:
    * I can view my Tasks, my Projects and account information.

### Updating Profile

* I want to be able to edit my Profile information by clicking an Edit button associated with the Profile.
  * When I'm on the `/profile/:id` or `/dashboard/:id` page of a project I created:
    * I can click "Edit" to make permanent changes to a Profile.
      * So that I can fix any errors or make changes in my account information.

### Deleting Profile

* I want to be able to delete my Profile (account) by clicking a Delete button associated with the Profile.
  * When I'm on the `/profile/:id` page of a project I created:
    * I can click a "Delete" to permanently delete a Profile (account) I have created.
      * So that if a Profile was accidently created or is no longer needed, it can be removed.