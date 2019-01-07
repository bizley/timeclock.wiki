1. Click `New Account` at Login page to create new account.
2. Enter email account and select proper email domain from the dropdown list. Combined email address must be unique in the database.
3. Enter first and last name.
4. Enter password. Password must be at least 6 characters long and must be complex enough.
5. Click blue `Register` button.

After creating account user is automatically signed in as regular user (employee).

## Configuring email domains

As mentioned in the [Installation](https://github.com/bizley/timeclock/wiki/Installation) section to change available email domains modify `/src/config/web.php` file and update `params` > `allowedDomains` key (default `['@company.com']`).

Registering account requires its email address to be in one of the provided domains. If you want to change this behavior you must prepare your own code. Current implementation is at `/src/models/RegisterForm.php` and `/src/views/site/register.php`.