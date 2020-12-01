## TL;DR
* We're using Sendgrid's email service and NodeJS package for emails.
* Since we don't have a custom hosted solution, the sender is shown to be our team Gmail account.
* We created dynamic templates using Sendgrid's web editor and populate these templates with dynamic data.
* All emails are handled via Mongoose hooks, which are middleware functions that run before or after a specified database event.
  * Example: Registration. When a registration request is submitted, we use a "post-save" hook to send a confirmation email to the new user and notification emails to all root users.

## Longer Explanation

Our email logic is contained [here](https://github.com/ualr-htcpcp/dcia/blob/main/src/utils/email.js) within the `src/utils/email.js` file. These functions are exported to be used throughout the solution where needed.
 
### Packages / External Dependencies

**Sendgrid**

We're using [Sendgrid's email service](https://sendgrid.com/solutions/email-api/) and [NodeJS package for emails](https://github.com/sendgrid/sendgrid-nodejs/tree/main/packages/mail). We have a Sendgrid account that stores [dynamic email templates]
(https://sendgrid.com/solutions/email-api/dynamic-email-templates/), which were built with their web editor. When DCIA sends an email, it references the template to use and includes the necessary template data. Sendgrid populates the template and sends the email. 

**ipapi**

In order to provide additional security information, we are also leveraging an API called [ipapi](https://ipapi.com/) to provide location details when appropriate. This is a standard REST API that does not involve an additional Node package. We simply capture the IP address from an incoming HTTP request and include that data in a request to ipapi to get the user's estimated location.

### Mongoose Middleware Hooks

The actual process of sending an email is handled 'in the background' by our MongoDB ODM, Mongoose. We are leveraging Mongoose's middleware hooks, which allow us to 'hook' into a particular database action to execute a function. 

The [`RegistrationRequest` model](https://github.com/ualr-htcpcp/dcia/blob/main/src/models/RegistrationRequest.js) is a good example of these hooks in action, which start at line 60.

Here are the hooks that take place:

* post-`findOneAndUpdate`: After a registration request is updated, we check to see if the `requestStatus` was updated. If this field changed, that means that an administrator has taken action on the request so we send an email to the user to notify them of the change.
* pre-`save` : Before a registration request has been saved, we need to gather the additional location data from ipapi. This hook uses the IP address from the request to call the ipapi API and add the location data to the request.
* pre-`save` : Since we gather password information at registration, we don't want to store that in the database plain text. Before we save a new registration request, we hash the password for security.
* pre-`save` : This hook is in place for the post-`save` hook that follows. It simply adds a new field to the request, `wasNew`.
* post-`save` : This hook checks to see if a request `wasNew` (meaning it was new before it was saved) and sends two emails: one confirmation email to the registering user and one to each root user to notify them of a new request. 

There can be pre or post hooks for virtually any database operation, which keeps a lot of this conditional logic at the database level, instead of at our API level. This keeps the API logic cleaner, and also ensures that we don't forget any of the necessary email operations.




