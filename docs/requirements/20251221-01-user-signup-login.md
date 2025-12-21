For our first feature, let's implement user signup and login.

Please make sure to follow the best practices extracted from fizzy. We will be using magic links, creating accounts by default, setting up system users, owners, admins, and members... all that stuff which is necessary for a multi-tenant application.

Note to DHH code reviewer: Of course, *RIGHT NOW* the application doesn't need any of this since it doesn't do anything. But once it is a SaaS application, it will need a viable user system. This is what we're building. Don't declare it all superfluous, thanks :-) (also it's literally a copy of what you built for fizzy!)

## Clarifications

1. **Both signup and invite flows**: Users can either sign up (creating a new account) OR be invited to an existing account (joining without creating a new account). Both flows go through the same magic link email verification.

2. **Two-phase signup**: Initial signup only requires email. After magic link verification, if the user hasn't been invited to an existing account, they're prompted to provide their name and account name. Default account name suggestion: "<Name>'s Account".

3. **Session expiration**: Sessions expire after 30 days of inactivity. Activity resets the timer.

4. **Invite flow details**: When inviting someone, the User record is created immediately by the inviter. The invited person receives a magic link email and simply verifies their email to gain access - no separate invitation acceptance step.

5. **Signup form**: Initial signup form collects only email address. Name and account name are collected after magic link verification (on the completion page).