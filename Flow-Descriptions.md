## Registration

### User registers
* User visits register page, inputs credentials and submits.
* Solution calls API and searches for existing registration requests. If found, the UI displays the error to the user.
* If no existing requests are found, a new registration request is created and the UI displays a success message.
* Email confirmation is sent to user, notification email is sent to all root users.

### Root user takes action
* Root user visits user access page, which displays a list of pending requests at the top.
* Root user can approve or deny this request and modify access level if needed.
* If approved: credentials from registration request is used to generate a new user with the appropriate access level.
  * Approved requests are removed from the "pending" list and populated in the existing users list on the user access page.
* If denied: registration request is kept on file with status denied, to prevent user from re-registering with the same credentials.
  * Denied requests remain in the "pending" list, should a root user want to take action at a later date
* In either case, a notification email is sent to the user to let them know of the result.