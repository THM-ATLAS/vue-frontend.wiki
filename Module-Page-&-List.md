# Purpose

ATLAS groups exercises based on their module. Modules, also known as courses, have a name, a description, teachers, tutors and students. Additionally, it can have tags which in turn can be assigned to its existing exercises.

# Module list
Located at `/modules/`

The module list is intended to be the entry point for users. It features name, icon and description of each module. Users can filter(TODO) and browse the modules, and click to visit a chosen module.

# Module page
Located at `/{moduleID}/` with `moduleID` being the ID assigned to one specific module

The module page should be the day-to-day page users visit to select their exercises or get more information about a module. It displays basic information about the module as well as information about teachers, tutors, and in the future, exercise packages.

## Module Management
Located at `/{moduleID}/manage/` with `moduleID` being the ID assigned to one specific module

The management page is used by teachers to edit the module roles of enrolled users. They can also manually enroll or remove a user from the module. This additionally is the place to edit or delete tags. Note: Tags can only be created when first assigning them to an exercise. Note also that this page can be used for administrators and teachers both, while the [module management](https://github.com/THM-ATLAS/vue-frontend/wiki/Admin-Area#module-management) section of the admin area is for administrators exclusively.

# API

These components make use of the API's [module](https://github.com/THM-ATLAS/spring-backend/wiki/Klassen#atlasmodule), [exercise](https://github.com/THM-ATLAS/spring-backend/wiki/Klassen#exercise) and [module user](https://github.com/THM-ATLAS/spring-backend/wiki/Klassen#moduleuser) (not to be confused with the global [user](https://github.com/THM-ATLAS/spring-backend/wiki/Klassen#atlasuser) class) classes and requests. 