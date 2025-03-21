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
* GET APPLICATION: GET /job/applications/:id
* DELETE APPLICATIONS: DELETE /job/applications/delete/:id

### Save Jobs
* SAVE JOB: POST /job/save
* UNSAVE: DELETE /job/save/:id
* GET SAVE: GET /job/save/query## 



### Resumes
* ADD RESUME: POST /resume/add
* GET RESUME: GET /resume/:id

### Quizzes
* ADD QUIZ TO THE SPECIFIC JOB: POST /jobs/:id/quizzes
* GET QUIZZES OF THE SPECIFIC JOB: GET /jobs/:id/quizzes
* GET SPECIFIC QUIZ OF SEPCIFIC JOB: GET /jobs/:id/quizzes/:quizId
* ADD CANDIDATE SUBMISSION RESPONSE TO SPECIFIC QUIZ: POST /jobs/:id/quizzes/:quizId/submissions
* GET SUBMISSIONS ON SPECIFIC QUIZ: GET /jobs/:id/quizzes/:quizId/submissions