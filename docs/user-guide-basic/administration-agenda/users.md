This page is used to list all users that had logged into the CyberRangeCZ Platform using arbitrary OIDC Provider. In the following table, each row represents one user. An administrator can view their roles by clicking the user's name that redirects the administrator to the [detail page](#user-detail) of a particular user. One user can be deleted by clicking on the delete button :material-delete:{: .red .icon } or multiple users can be deleted by checking users with checkboxes situated on the left side of the row and clicking the ![Delete button](/img/buttons/big-delete-button.png){: .inline-button } button.

![user-overview](/img/user-guide-basic/administration-agenda/users/users-overview.png){: .center .radius-image .shadow }

To download a YAML file with the credentials (login + password) of the users generated/created in the local OIDC provider click the ![Get users credentials button](/img/buttons/get-users-credentials-button.png){: .inline-button } button. In order to import users who haven't been logged in yet and you would like to assign them roles click the ![Import users button](/img/buttons/import-users-button.png){: .inline-button } button. The following pop up window will be displayed:

![upload-users](/img/user-guide-basic/administration-agenda/users/upload-users.png){: .center .radius-image .shadow style="max-height: 250px !important;" }

Then select or drop one or more files with the following structure:

```
{
  "users": [
     {
       "sub": "test-user", (MANDATORY)
       "iss": "https://test.oidc.com/oidc/", (MANDATORY)
       "full_name": "Test User", (OPTIONAL)
       "given_name": "Test", (OPTIONAL)
       "family_name": "User" (OPTIONAL)
     },
     {
       ...
     }
  ],
  "group_name": "TEST GROUP" (OPTIONAL)
}
```

Field `users` represents a list of users to import. Each user object has several fields. Fields `sub` and `iss` must match the user login and URL of the OIDC provider that users will use to log in to CyberRangeCZ Platform. It’s a good idea to copy the issuer URL from the table (column `Issuer`) on the **User Overview** page. Fields like `full_name`, `given_name`, and `family_name` are optional. They will be filled/updated as soon as the user logs in for the first time. Imported users are always assigned [default roles](../../user-guide-advanced/users-and-groups/roles.md#trainee).
Field `group_name` is also optional. If you don't define it, the users will be created, however, you need to manually assign them to other groups. Otherwise, the group will be created (a group with the same name cannot exist) and users will be assigned to it, so you can easily add roles to the group or import users to another group.

For each selected file, the window shows preview cards with the name, `sub`, and issuer of the users in the file. A file that cannot be imported is marked with the reason, for example when it lists no users or a user lacks the `sub` or `iss` field. The **Confirm** button is enabled only when every selected file can be imported. The files are then imported one after another; a file that fails is reported by its name and does not stop the others.

## User Detail

The page consists of two panels. The first panel displays the username, email (if provided), and the user's number of roles. The second panel shows the list of the roles and the microservice name to which the role belongs. Upon clicking on one of the roles, its description is expanded. It is also possible to expand or collapse all these details at once.

![user-detail](/img/user-guide-basic/administration-agenda/users/users-detail.png){: .center .radius-image .shadow }
