## Users

### Sign Up
**As an unregistered user, I want to be able to sign up for a NextHire account so I can track my job applications**

**When I visit the home page:** 
- I want to see a ‘sign up’ option

**When I click ‘sign up’:** 
- I want to: Enter my email, username, and preferred password on a clearly laid out form.
- I want to be logged in upon successful completion of the form so that I can seamlessly access the site's functionality

**When I enter invalid data on the sign-up form** 
- I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password) so that I can try again without needing to refill forms I entered valid data into.

### Log In:
**As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.** 

**When I visit the home page:**
- I want to see a ‘log in’ option. 

**When I click  ‘log in’** 
- I want to: Enter my email and password on a clearly laid out form.
- I want to be logged in upon successful submission of the form so that I can access my account features.

**When I enter invalid data on the sign-up form** 
- I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password) so that I can try again without needing to refill forms I entered valid data into.

### Demo User 
**As an unregistered and unauthorized user, I would like an easy-to-find button on the home page that allows me to visit the site as a guest without signing up or logging in.** 

**When I’m on the home page:** 
- I can click on a **"Demo User"** button to log me in and allow me access as a normal user so that I can test the site's features and functionality without needing to stop and enter credentials. 

### Log Out 
**As a logged-in user, I want an easy-to-find log-out button on the navigation bar.** 

**While on any page of the site:** 
- I can click a **"Log Out"** button to sign out of my account and be redirected to the home page, ensuring I can easily exit the app. 

## Job Applications 

### Create Job Application 
**As a logged-in user, I want to be able to create a new job application.** 

**When I’m on the `/applications` page:** 
- I can create a new job application so I can enter the details of the job I’m applying for in the **"Create Job Application"** form. 

**When I enter invalid data on the form:** 
- I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries so that I can try again without needing to refill forms I entered valid data into. 

### View Job Applications 
**As a logged-in user, I want to be able to view all my job applications.** 

**When I’m on the `/applications` page:** 
- I can see a list of all my job applications, separated into categories (**Upcoming, Submissions, Interviews, Rejections, Offers**), allowing me to quickly see the status of each application. 
- Clicking on a job application allows me to view its details. 

**When I’m on the `/applications/:id` page:** 
- I can see all the details for the job application, allowing me to track my progress in the application process and reference the information for other job applications. 

### Update Job Applications 
**As a logged-in user, I want to be able to edit a job application.** 

**When I’m on the `/applications` page:** 
- I can move an application between the application categories via a **drag-and-drop** method. This successfully updates the application’s status on the application itself. 

**When I’m on the `/applications/:id` page:** 
- I can edit any of the fields I previously entered so that I can change or update information about the job application. 

### Delete Job Applications 
**As a logged-in user, I want to be able to delete a job application.** 

**When I’m on the `/applications/:id` page:**
- I can click a **"Delete"** button to remove the application. 
- Clicking a button to confirm deletion removes the application and redirects me to the applications page, where I will no longer see the deleted job application. 

## Common Questions 

### Create Common Questions 
**As a logged-in user, I want to be able to create responses to common application questions for use in future applications.** 

**When I’m on the `/common-questions` page:** 
- I can create a new question and response through the **"Common Application Question"** form. 

**When I enter invalid data on the form:** 
- I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries so that I can try again without needing to refill forms I entered valid data into. 

### View Common Questions 
**As a logged-in user, I want to be able to view all my questions and responses.** 

**When I’m on the `/common-questions` page:** 
- I can see a list of questions I have created, allowing me to quickly see a list of all of the questions I have addressed. 
- Clicking on a question allows me to see its details. 

**When I’m on the `/common-questions/:id` page:** 
- I can see the question and the response, allowing me to reference the information for other job applications. 

**As a logged-in user, I want to be able to pre-fill responses to application-specific questions with the responses from my common questions.** 

**When I’m in the `/applications/:id` page or the ‘Create Application’ form:** 
- I can add a new application question and pre-fill the response to that question with a response from my **Common Questions**. 
- Making changes to the question or response on an application does NOT update the question or response from my **Common Questions** page. Instead, it allows me to create variations for each individual application. 

### Update Common Questions 
**As a logged-in user, I want to update a common question and/or response.** 

**When I’m on the `/common-questions/:id` page:** 
- I can edit any of the fields I previously entered so that I can change or update the question and response. 
### Delete Common Questions 

**As a logged-in user, I want to delete a common question and/or response.** 

**When I’m on the `/common-questions/:id` page:** 
- I can click a **"Delete"** button to remove the question and its response. 
- Clicking a button to confirm deletion removes the question and redirects me to the **Common Questions** page, where I will no longer see the deleted question and its response.