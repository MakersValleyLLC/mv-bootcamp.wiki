# <BootCamp/> Project 1 Spec Sheet
## Description
For the chat web-app we’re building, the most essential part of that app is what we’re building here, the users who we’ll be calling Makers. For this project, we’ll be building the system that will bring our makers to life, enabling them to create an account, be invited to create an account, login, change their password and view and update their profile.
## Key Functionalities
There will be two user roles that the chat app will be built around:
### Makers
- Create an account
- Login
- Reset password
- Update profile
### Admin
- Update and delete users
- Invite new users to join chat app via email
## Backend Key Deliverables
### User API
- Build a User API for request from the front end to be able to accomplish what is required
- The API should also be able to provider user data through get requests
### Passport
- Implement Laravel Passport to be used for user authentication
### SendGrid for Emails
- Connect to SendGrid for email deliverability
## Frontend Key Deliverables
### Login/Password Reset
- Create the UI and UX for the login and password reset screens
# User profile
- Build a user profile for each maker and admin
# User invite email
- Create a user invite email to be used by the backend team to send invite to new users
# New Account Created Email
- Create a new account created email which will be sent to new users once an account has been successfully created by invite or the maker
# Account setup
- Create a screen to enable account update and password setting
- Create account
- Create a screen for new makers to create accounts
## Project Duration
- 1 month
- 18th December 2017 – 18th January 2018
## Important Note
- All actions needed to be taken from the frontend must be done through AJAX API requests.
- Backend API tests can be done through requests from blade templates and blade templates must be used for this only
- Watch out for CORS issues
- Local API testing can be done through bootcamp.mv for the API endpoint but for system testing, bootcamp.makersvalley.net/api would be used as the endpoint
- Documentation is very essential for both frontend and backend
- Make sure you commit at the end of each day and run an update at the beginning of each day so your branch is not behind.

**May the force be with you**