# Einleitung
(Lucas ~3min)

* Das Problem
  * Coronasemester haben das Onlinestudium in den Vordergrund gebracht, es soll auch weiterhin existieren
  * Derzeit werden Aufgaben in langen LaTeX/Word-PDFs via Moodle vermittelt
  * Abgaben werden uneinheitlich gelöst (Moodle, Mail, Abgabesysteme)
* Die Lösung
  * Einladende Lernplattform zum Sammeln, Bearbeiten, Abgeben von Aufgaben
  * Vorlage für zukünftige Einbindung an Module
  * Aufgaben mit Markdown geschrieben, LaTeX Rechnungen/Blöcke möglich
  * Unterstützung für THM (LDAP)-Accounts, Gastaccounts
  * Öffentliche Module (z.B. Brückenkurse) können jederzeit abgerufen werden

# Frontend

## [Exercises & Submissions](/THM-ATLAS/vue-frontend/wiki/Exercises)
(Vanessa, ~5min)

Show-and-tell:
* Aufgabe betrachten
* Erstellen/Bearbeiten von Aufgaben
* Abgabe erstellen
* Abgaben bewerten

## [Module Page and Module List](/THM-ATLAS/vue-frontend/wiki/Module-Page-&-List)
(Hendrik, ~4min)

Show-and-tell:
* Modulsuche
* Modulseite (Aufgaben, Lehrpersonal & Tutor:innen, Dokumente)
* Modulmanager (Einschreiben, Modulrechte, Assets, Tags)

## [Misc](/THM-ATLAS/vue-frontend/wiki/Miscellaneous)
(Hendrik, ~4min)

Show-and-tell:
* Anmelden und Registrieren
* Profilseite, Einstellungen
* Hilfeseite
* Benachrichtigungen

## [Admin](/THM-ATLAS/vue-frontend/wiki/Admin-Area)
(Maxim, ~4min)

Show-and-tell:
* User Management
* Exercise Management
* Module Management
* Tag Management

## [Technical](/THM-ATLAS/vue-frontend/wiki/Technical)
(Hendrik, ~5min)

* Vuetify
* Axios
* Themes
* I18n
* Github Actions, Issues, PRs

# Backend

## Einleitung: Technologien
Nina
* Kotlin,
* Spring,
    * [Controller](/THM-ATLAS/spring-backend/wiki/RestController)
    * [Repositories](/THM-ATLAS/spring-backend/wiki/Repositories)
    * [Klassen](/THM-ATLAS/spring-backend/wiki/Classes)
    * [Services](/THM-ATLAS/spring-backend/wiki/Services)
    * [Frontend über Spring (Gradle)](/THM-ATLAS/spring-backend/blob/master/build.gradle.kts)
* Postgres (mehr von Fabi im Abschnitt zur Datenbank),
    * warum kein MongoDB
* [Adminer](http://atlas.mni.thm.de/adminer/),
* NGINX,
* Docker,
* [Portainer](http://atlas.mni.thm.de/portainer/)

## API Dokumentation
Sebastian
* http://atlas.mni.thm.de/api/docs
* [Wiki](/THM-ATLAS/spring-backend/wiki/API-Documentation)

## Datenbank
* Warum Postgres
    * Warum nicht MongoDB
* Aufbau
* Anbindung

## Exceptions
Lucas (~3min)
* [Exceptions](/https://github.com/THM-ATLAS/spring-backend/tree/development/src/main/kotlin/com/example/atlasbackend/exception)
* [ApiError](https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/exception/ApiError.kt) Klasse als Struktur für Errors
* [Exceptions.kt](https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/exception/Exceptions.kt) als Sammlung von Exceptions zur Übersicht und Objektdeklarierung
* [GlobalExceptionHandler](https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/exception/GlobalExceptionHandler.kt) als Initialisierung der Exception Klassen, welche aus jeder anderen Klasse aus mit einem simplen "throw" geworfen werden können. Wirft den Timestamp, Errorcode, Errortyp und eine benutzerdefinierte Beschreibung des Fehlers.
* Simple Erweiterung durch anlegen von neuen Objekten und Copy-Paste im GlobalExceptionHandler
* Permissionüberprüfung via Exceptions [(Permissions)](https://github.com/THM-ATLAS/spring-backend/wiki/Permissions)



## User (Settings)
Nina
* [Klasse](/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/classes/AtlasUser.kt)
* [Controller](/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/controller/UserController.kt)
* [Repository](/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/repository/UserRepository.kt)
* [Service](/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/service/UserService.kt)

## [Roles](/THM-ATLAS/spring-backend/wiki/Roles)
Nina
* [Permissions](/THM-ATLAS/spring-backend/wiki/Permissions)
* [Klasse](/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/classes/Role.kt)
* [Controller](/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/controller/RoleController.kt)
* [Repository](/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/repository/RoleRepository.kt)
* [Service](/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/service/RoleService.kt)

## Assets
Fabi
* [Klasse](/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/classes/Asset.kt)
* [Controller](/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/controller/AssetController.kt)
* [Repository](/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/repository/AssetRepository.kt)
* [Service](/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/service/AssetService.kt)

## Submissions
Nina
* MC Submission, FreeSubmission, FileSubmission, CodeSubmission
* MC Schema vs MC Abgabe
* Bewertung von Submissions

## Exercises
Lucas
* [Klasse](https://github.com/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/classes/Exercise.kt)
* [Controller](https://github.com/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/controller/ExerciseController.kt)
* [Service](https://github.com/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/service/ExerciseService.kt)
* [Repository](https://github.com/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/repository/ExerciseRepository.kt)

## Icons
Sebastian
* [Klasse](/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/classes/AtlasIcon.kt)
* [Controller](/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/controller/IconController.kt)
* [Service](/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/service/IconService.kt)
* [Repository](/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/repository/IconRepository.kt)

## Modules
Lucas
* [Klasse](https://github.com/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/classes/AtlasModule.kt)
* [Controller](https://github.com/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/controller/ModuleController.kt)
* [Service](https://github.com/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/service/ModuleService.kt)
* [Repository](https://github.com/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/repository/ModuleRepository.kt)

## Notifications
Sebastian
* [Klasse](/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/classes/Notification.kt)
* [Controller](/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/controller/NotificationController.kt)
* [Service](/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/service/NotificationService.kt)
* [Repository](/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/repository/NotificationRepository.kt)
* automatisches Erstellen im [ExerciseService](/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/service/ExerciseService.kt)
* automatisches Erstellen im [SubmissionService](/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/service/SubmissionService.kt)

## Ratings
Nina

## Tags
Nina

## [Security](/THM-ATLAS/spring-backend/wiki/Security)
Nina
* [Ordner](/THM-ATLAS/spring-backend/tree/master/src/main/kotlin/com/example/atlasbackend/security)
* AtlasAuthFilter, 
* LDAPAuthenticationManager, 
* AtlasAuthentication, 
* UserDetailsService, 
* AtlasUser, 
* Roles, 
* SecurityConfig

LDAP: Fabi