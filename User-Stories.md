# Users

## Sign Up

- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the `/signup` page:
    - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
      - So that I can seamlessly access the site's functionality
- When I enter invalid data on the sign-up form:
  - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  - So that I can try again without needing to refill the forms I entered valid data into.

## Log in

- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the `/login` page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the lob-up form.
      - So that I can seamlessly access the site's functionality
- When I enter invalid data on the log-up form:
  - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill the forms I entered valid data into.

## Demo User

- As an unregistered and unauthorized user, I would like an easy-to-find and clear button on the navbar to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the `/signup` or `/login` pages:
    - I can click on a Demo User button to log in and allow me access as a normal user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out

- As a logged-in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to `/`.
      - So that I can easily log out to keep my information secure.

## Browsing and Viewing Spots

- As a user, I want to be able to easily view all the spots available.
  - While on the landing page of the site:
    - I can click on any spot to be redirected to `/:spotId/:spotname`.
      - So that I can easily find out more information on the spot.

## Viewing Spot details

- As a user, I want to be able to view all of the spots information
  - While on the `/:spotId/:spotname` page:
    - I want to be able to see all the specific information about a spot
      - So that I can easily see if it meets my needs

## Booking a trip

- As a logged in User I want to have the ability to book a trip

  - While on the `/:spotId/:spotname` page:
    - I can fill out a simple form that is easily identifiable
      - So I can quickly book my stay
    - I want to be notified if I did anything incorrectly upon submission
      - So that if my booking fails I am aware it didn't go through.
    - I want to be notified that my booking was successful.
      - So that I don't accidentally book the stay multiple times.

- As a logged-out unauthorized User I want to be prompted with a sign-in option when trying to book a trip.
  - So that I don't go through the process of booking without having an account.
## Viewing Current bookings
-As a logged-in User I want to have the ability to view all of the trips I have booked
  - While on the `/:username` page:
     - I can view edit or delete my currently booked trips
        - So that I can easily manage my bookings.
## Reading Reviews

- As a user, I want to be able to view the reviews on the spot under the details.
  - While on the `/:spotId/:spotname` page:
    - So that I can easily see other users' thoughts when determining if I want to book a stay.

## Creating Reviews

- As a user, I want to be able to add reviews on the spot under the details.
  - While on the `/:spotId/:spotname` page:
    - So that my opinion can be voiced to other users.

## Updating Reviews

- As a user, I want to be able to update my reviews on the spot under the details.
  - While on the `/:spotId/:spotname` page:
    - So that if my opinion changes or my reviews had an inaccuracy I can fix it without having to make a new one.

## Deleting Reviews

- As a user, I want to be able to delete my reviews on the spot under the details.
  - While on the `/:spotId/:spotname` page:
    - So that if I no longer want my opinion to be there I can remove it.