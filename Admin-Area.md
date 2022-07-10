# Purpose

The admin area is used by website administrators to manage users, modules and exercises.
**Note that teachers are *not* a subset of website administrators.** They should not use the admin area and rather use the module management page for module management.

# Sections

## Landing Page
Located at `/admin/`

The landing page instructs the administrator to select a section (user, modules, exercises, tags) to manage. 
 
## User Management
Located at `/admin/users/`

The user management page is used to create new, and edit and delete existing [users](/THM-ATLAS/spring-backend/wiki/Classes#atlasuser). These edits will override whatever is initially fetched by [LDAP](/THM-ATLAS/spring-backend/wiki/Security#ldapauthenticationmanager). 

Additionally, users can be assigned or unassigned global roles which will [grant or revoke permissions](/THM-ATLAS/spring-backend/wiki/Permissions). **Note that these roles differ from the (local) module roles given using the module manager.**

## Exercise Management
Located at `/admin/exercises/`

The exercise management page is used to create new, and view, edit and delete existing [exercises](/THM-ATLAS/spring-backend/wiki/Classes#exercise). This page displays all exercises, regardless of the module they are a part of. 

## Module Management
Located at `/admin/modules/`

**Not to be confused with the module management panel of an individual module.** This page is used to edit basic metadata (Name, Description) of [modules](/THM-ATLAS/spring-backend/wiki/Classes#atlasmodule), as well as delete them or create new ones.

## Tag Management
Located at `/admin/tags/`

This page is used to edit the Name of [tags](/THM-ATLAS/spring-backend/wiki/Classes#atlasmodule), as well as delete them or create new ones.