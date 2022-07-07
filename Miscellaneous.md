# Login

Located at `/login/`

ATLAS requires authentication via LDAP. Users can either log in with their THM account or request a guest account. However, guest accounts do not have full access to all features of ATLAS.

Detailed information about user roles and permissions can be found [here](/THM-ATLAS/spring-backend/wiki/Permissions).

# Register

Located at `/register/`

Users can register a guest account for limited access within ATLAS. 

# Profile Page

Located at `/u/{userID}/` with `userID` being the ID of the logged in user

The profile page allows users to see their full name, username, profile picture and global roles (admin, student, guest and teacher).   
Currently none of these can be edited by users themselves.

# Help Page

Located at `/help/`

The help page provides information about the concept and current features of ATLAS, just as this wiki does.

# Settings

Located at `/settings/`

On the settings page, users can set their preferred theme (dark, light) and language (German, English). These preferences are being saved in the database and loaded when the user logs in.