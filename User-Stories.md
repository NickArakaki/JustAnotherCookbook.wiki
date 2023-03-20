# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, first name, last name, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and an unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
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
    * I can log out of my account and be redirected to a page displaying recent Recipes.
      * So that I can easily log out to keep my information secure.

## Recipes

### Create Recipes

* As a logged in user, I want to be able to post new Recipes.
  * When I'm on the `/new-recipe` page:
    * I can write and submit a new Recipe.
      * So that I can share my wonderful recipes with the world.

### Viewing Recipes

* As a logged in or logged out user, I want to be able to view a selection of the most recent Recipes.
  * When I'm on the `/recipes` page:
    * I can view the ten most recently posted Recipes in each category.
      * So that I can read and interact with get inspiration for what meals I want to make.

* As a logged in or logged out user, I want to be able to view a specific Recipe and its associated Reviews and Rating.
  * When I'm on the `/recipes/:id` page:
    * I can view the content of the Recipe, as well as the associated Reviews and Rating.
      * So that I can read and interact with the opinions of others in the community, and add my own thoughts and critiques in the Reviews.

### Updating Recipes

* As a logged in user, I want to be able to edit my Recipes by clicking an Edit button associated with the Recipe anywhere that Recipe appears.
  * When I'm on the `/recipes`, `/recipes/:id`, or `/users/:id/recipes` pages:
    * I can click "Edit" to make permanent changes to Recipes I have posted.
      * So that I can fix any errors I make in my Recipes.

### Deleting Recipes

* As a logged in user, I want to be able to delete my Recipes by clicking a Delete button associated with the Recipe anywhere that Recipe appears.
  * When I'm on the `/recipes`, `/recipes/:id`, or `/users/:id/recipes` pages:
    * I can click "Delete" to permanently delete a Recipe I have posted.
      * So that when I realize my recipe needs further refining before being unveiled to the world, I can easily remove it.

## Reviews

### Create Review

* As a logged in user, I want to be able to post a new Review for a Recipe.
  * When I'm on the `/recipes/:id` page:
    * I can write and submit a new Review.
      * So that I can share my wonderful critiques and experiences with the world.

### Viewing Recipes

* As a logged in or logged out user, I want to be able to view a selection of the most recent Recipes.
  * When I'm on the `/recipes` page:
    * I can view the ten most recently posted Recipes in each category.
      * So that I can read and interact with get inspiration for what meals I want to make.

* As a logged in or logged out user, I want to be able to view a specific Recipe and its associated Reviews and Rating.
  * When I'm on the `/recipes/:id` page:
    * I can view the content of the Recipe, as well as the associated Reviews and Rating.
      * So that I can read and interact with the opinions of others in the community, and add my own thoughts and critiques in the Reviews.

### Updating Recipes

* As a logged in user, I want to be able to edit my Recipes by clicking an Edit button associated with the Recipe anywhere that Recipe appears.
  * When I'm on the `/recipes`, `/recipes/:id`, or `/users/:id/recipes` pages:
    * I can click "Edit" to make permanent changes to Recipes I have posted.
      * So that I can fix any errors I make in my Recipes.

### Deleting Recipes

* As a logged in user, I want to be able to delete my Recipes by clicking a Delete button associated with the Recipe anywhere that Recipe appears.
  * When I'm on the `/recipes`, `/recipes/:id`, or `/users/:id/recipes` pages:
    * I can click "Delete" to permanently delete a Recipe I have posted.
      * So that when I realize my recipe needs further refining before being unveiled to the world, I can easily remove it.