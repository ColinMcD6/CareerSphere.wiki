## API Management (Routes)

### Account Management
* SIGN UP API: POST /auth/signup
* VERIFY EMAIL API: GET /auth/email/verify/:code
* LOGIN IN API: POST /auth/login
* LOGOUT API: GET /auth/logout
* FORGOT PASSWORD API: POST /auth/password/forgot
* RESET PASSWORD API: POST /auth/password/reset

### User Profile and Role Management
* USER DETAILS: GET /user
* UPDATE USER DETAILS: PUT /user/update

### Job Posting
* GET JOB POSTINGS: GET /job
* GET SPECIFIC JOB POSTING: GET /job/:id
* POST NEW JOB POSTING: POST /job/add

### Jobs Applications
* APPLY FOR JOB: POST /job/applications/apply
* CHECK APPLICATIONS: GET /job/applications/all/query?employer_id={empId}&job_id={jobId}

### Resumes
* ADD RESUME: POST /resume/add
* GET RESUME: GET /resume/:id
