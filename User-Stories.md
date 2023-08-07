# User Stories

## User Auth

# Sign Up

- As an unregistered and unauthorized user, I want to sign up for the website via a sign-up form.
- When I'm on the `/signup` page:
  - I would like to be able to enter my email, first name, last name, and preferred password on a clearly laid-out form.
  - Upon successful completion of the sign-up form, I expect the website to create an account for me and log me in.
- When I enter invalid data on the sign-up form:
  - I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).

# Log In

- As a registered user, I want to log in to the website using my email and password.
- When I'm on the `/login` page:
  - I would like to enter my email and password on a clearly laid-out form.
  - Upon successful completion of the log-in form, I expect the website to log me in.
- When I enter invalid data on the log-in form:
  - I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).

#### Demo User

- As an unregistered and unauthorized user, I want to access the site using a Demo User login without signing up.
- When I'm on either the `/signup` or `/login` pages:
  - I can click on a Demo User button to log in and access the site's features.

#### Log Out

- As a logged-in user, I want to log out of my account.
- While on any page of the site:
  - I can log out of my account and be redirected to a different page (e.g., homepage).

# Products

#### View Products

- As a user, I want to view products organized by categories.
- When I'm on the `/products` page:
  - I can browse and view products sorted by categories, each displaying their name, image, description, and price.

#### Search Products

- As a user, I want to search for specific products using keywords.
- When I'm on the `/products` page:
  - I can enter keywords in a search bar to filter and display relevant products.

# Buy Products

#### Add to Cart and Purchase

- As a user, I want to add products to my cart and purchase them.
- When I'm viewing a product's details:
  - I can click a button to add the product to my cart.
- When I'm on the `/cart` page:
  - I can view the products in my cart and proceed to purchase them, which will log the purchase to my account.

#### Update Order

- As a user, I want to update my order's quantity before purchase.
- When I'm on the `/cart` page:
  - I can adjust the quantity of products in my cart before proceeding to purchase.

#### Cancel Order

- As a user, I want to cancel my order before completing the purchase.
- When I'm on the `/cart` page:
  - I can remove products from my cart, effectively canceling the order.

# Reviews

#### Write Reviews

- As a user who has purchased a product, I want to write reviews for products.
- When I'm viewing a product's details:
  - I can submit a review, including a rating and written feedback.

#### Edit and Delete Reviews

- As a user, I want to edit and delete my own reviews.
- When I'm viewing a product's details and I have written a review:
  - I can edit or delete my own review.
