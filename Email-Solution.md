## TL;DR
* We're using Sendgrid's email service and NodeJS package for emails.
* Since we don't have a custom hosted solution, the sender is shown to be our team Gmail account.
* We created dynamic templates using Sendgrid's web editor and populate these templates with dynamic data.
* All emails are handled via Mongoose hooks, which are middleware functions that run before or after a specified database event.
  * Example: Registration. When a registration request is submitted, we use a "post-save" hook to send a confirmation email to the new user and notification emails to all root users.

## Longer Explanation



