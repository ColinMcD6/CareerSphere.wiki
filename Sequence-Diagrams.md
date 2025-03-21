# Account Management Feature

## User Story: 

### Sign-Up for Site
As a user, I want to sign up with my email and password so that I can create an account. (Here: Email Service refers to RESEND API used to send email)

![Sign Up For Site Flow](https://github.com/ColinMcD6/CareerSphere/blob/6ad0b08b9c23b94ea6e62e96e682c6fde90d1ca2/documentation/Sequence%20Diagrams/SIGNUP%20FLOW-%20POST%20%3Aauth%3Asignup.png)

### User LogIn
As a user, I want to be able to login so I can access the website.

![Log In Flow](https://github.com/ColinMcD6/CareerSphere/blob/6ad0b08b9c23b94ea6e62e96e682c6fde90d1ca2/documentation/Sequence%20Diagrams/LOGIN%20FLOW-%20POST%20%3Aauth%3Alogin.png)

### Reset Password
As a user, I want to be able to reset my password in case I forget it. (Here: Email Service refers to RESEND API used to send email)

![Reset Password Flow](https://github.com/ColinMcD6/CareerSphere/blob/6ad0b08b9c23b94ea6e62e96e682c6fde90d1ca2/documentation/Sequence%20Diagrams/FORGOT%20%20(POST%20%3Aauth%3Apassword%3Aforgot)%20AND%20RESET%20PASSWORD%20(POST%20%3Aauth%3Apassword%3Areset)%20FLOW.png)

### User Logout
As a user, I want to log out so that no one else can access my account on my device.

![Log Out Flow](https://github.com/ColinMcD6/CareerSphere/blob/6ad0b08b9c23b94ea6e62e96e682c6fde90d1ca2/documentation/Sequence%20Diagrams/LOGOUT%20FLOW-%20GET%20%3Aauth%3Alogout.png)

### Role Based Access Control
As a user, I want to access only the features available to my role so that I don’t see unnecessary options and unauthorized users should not have access to information.

![RBAC FLow](https://github.com/ColinMcD6/CareerSphere/blob/6ad0b08b9c23b94ea6e62e96e682c6fde90d1ca2/documentation/Sequence%20Diagrams/RBAC%20-%20GET%20%3Auser.png)

### User Profile Management
As a user, I want to store and update my profile information so that I can present myself effectively. (Will add implementations to add personal info, documents and links to profile)

![User Profile Management Flow](https://github.com/ColinMcD6/CareerSphere/blob/6ad0b08b9c23b94ea6e62e96e682c6fde90d1ca2/documentation/Sequence%20Diagrams/USER%20PROFILE%20MANAGEMENT%20-%20PUT%20%3Auser%3Aupdate.png)

# Employer Portal

## User Story: 

### Employers Can Create Job Postings
As an employer, I should be able to create a job posting that is visible to candidates so that they can find the post and apply to it if interested.

![Create Job Posting Flow](https://github.com/ColinMcD6/CareerSphere/blob/6ad0b08b9c23b94ea6e62e96e682c6fde90d1ca2/documentation/Sequence%20Diagrams/Employer%20Portal%20Create%20Job%20Posting.png)

### Employers Can Manage Applicants
As an employer, I should be able to track and access candidates who have applied for a job so that I can quickly select the best candidates for interviews. (Implemented to only see applicant's username for now)

![Track Applicants Username Flow](https://github.com/ColinMcD6/CareerSphere/blob/6ad0b08b9c23b94ea6e62e96e682c6fde90d1ca2/documentation/Sequence%20Diagrams/Employer%20Portal%20-%20See%20who%20applied%20for%20their%20job.png)

# Candidate Portal

## User Story:

### View Job Postings
As a candidate, I should be able to view job postings so that I can be informed about the available jobs and View Specific Job selected

![View Specific Job Posting](https://github.com/ColinMcD6/CareerSphere/blob/6ad0b08b9c23b94ea6e62e96e682c6fde90d1ca2/documentation/Sequence%20Diagrams/Candidates%20can%20view%20specific%20job%20posting.png)

### Resume Upload & Management and Apply to Job Postings
As a candidate, I should be able to apply to a job listing by uploading my resume so that the employer knows that I want the position.

![Apply to Job Postings Flow](https://github.com/ColinMcD6/CareerSphere/blob/6ad0b08b9c23b94ea6e62e96e682c6fde90d1ca2/documentation/Sequence%20Diagrams/Candidates%20can%20apply%20for%20Job-%20.png)

# Quizzes for Job Postings

![Employers create quizzes, candidates attempt quiz, get scored and employer can see results in leaderboard](https://github.com/ColinMcD6/CareerSphere/blob/d527e05b7e002029e8c0560b790be16911b69ecd/documentation/Sequence%20Diagrams/Quizzes%20-%20Sequence%20Diagram.png)

# Recommendation Engine

![Update user preference when candidate applies for job](https://github.com/ColinMcD6/CareerSphere/blob/d527e05b7e002029e8c0560b790be16911b69ecd/documentation/Sequence%20Diagrams/Job%20recommendation%20feature%20apply.png)

![Sorting the job posting based on preferences](https://github.com/ColinMcD6/CareerSphere/blob/d527e05b7e002029e8c0560b790be16911b69ecd/documentation/Sequence%20Diagrams/Job%20recommendation%20feature%20jobs.png)

# Search Engine

![Search for job and display specific matches](https://github.com/ColinMcD6/CareerSphere/blob/d527e05b7e002029e8c0560b790be16911b69ecd/documentation/Sequence%20Diagrams/Job%20search%20feature.png)
