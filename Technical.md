# Purpose

The [Usage](#usage) section of this page describes setting up and usage of the Frontend of ATLAS. Refer to the [internal structure](#internal-structure) section to learn more about how this project is structured and which (internal) features it offers. Github actions...

# Usage

## Installation

To be able to use ATLAS locally, first clone this repo as well as the [Backend repo](/THM-ATLAS/spring-backend). Set the environment variables for the Backend as explained in the Backends [README](THM-ATLAS/spring-backend/blob/development/README.md) and start the Backend.

To start the Frontend, you will need [Node.js](https://nodejs.org/en/) to use their package manager npm. Once installed, navigate to the project folder and run `npm install` to fetch all required dependencies used in the Frontend. Refer to the following sections for execution.

## Use in development

During development, npm offers the command `npm run serve`, which will host a live updating version of the Frontend at `localhost:3000`, provided this port is free and the config has not been modified. The host path will also be displayed in the console.

During development you may need to use a browser without CORS to allow communication between Backend and Frontend. On Linux, you can start Google Chrome without CORS like this:
```bash
google-chrome --disable-web-security --user-data-dir=/chromeTemp
```

Note that for development of the THM version of ATLAS, you will need to be in the THM Network. Eduroam Wi-Fi will not suffice due to firewalls, so you either need Ethernet access or connect to the VPN.

## Use for production

Refer to the Backend [README](THM-ATLAS/spring-backend/blob/development/README.md) for setup using the ATLAS Backend. To manually build the Frontend, use `npm run build`. Building the frontend either way will generate static HTML, CSS and JS files for hosting.

# Internal structure

## Files and folders

The core concept of this project is the separation of *Views* and *Components* (to learn more about components or other vue features, refer to their [Guide](https://vuejs.org/guide/essentials/component-basics.html). Views (stored in `/src/views/`, sometimes called *pages*) generally contain the base layout of a page, as well as navigation features like the navbar and footer. Navigation is also realised by components. The content of the page, often shown as a white box within a slightly darker background on the website, is comprised of at least one component. All components are stored in the `/src/components/` folder or its subfolders.

## Features

### Vuetify

The ATLAS Frontend uses the [Vuetify](https://vuetifyjs.com/) 3 Framework, which is currently in Beta. Generally speaking, html tags starting with `<v-...>` are likely provided by Vuetify.

### Axios

The project utilizes [Axios](/axios/axios) to communicate with the backend api. There are services defined in `/src/services/` for all api calls the backend offers which can be used within components and - not encouraged but possible - views. Calls to a service usually return a Promise containing an `AxiosResponse`, which upon success will contain the response from the Backend in their `.data` field.

Some HTTP codes, namely *401* (Unauthorized), *403* (Forbidden), *404* (Not found) and *500* (Internal server error), will cause a temporary snackbar to display alerting the user of the error. All other errors should be handled by the calling components (optimally also these). The snackbar is created in `src/App.vue`.

### Themes

ATLAS currently features two themes - light and dark -  with light theme being the default. The light theme uses the THM colors where appropriate, while the dark theme focuses on shades of grey. Themes are defined in `src/helpers/theme.ts`.

### I18n

The ATLAS project provides default internationalization for the English and German languages. Files associated with i18n can be found in `src/i18n/`. 

To add a new language, create the translation file (for example `/src/i18n/es.ts` for a Spanish translation), ensure all translation strings are present and translated, then add the translation to the entries in `src/main.ts`

### Routing

Routing within ATLAS is handled by vue-router. Routes are defined in `/src/router/index.ts`, where links are linked with views.

To add a new route, add the entry to the `routes` array. Note that subpages (separated by `/`) starting with a colon like `:name` are wildcards. Their content is provided to components in the `route.props.name` field.

Note that the Backend has its own routing which will process all `/api/` calls and some exceptions. It will also block calls made by unauthorized users and redirect to `/login` or yield errors in case the user has insufficient permissions.

# Github features

## Actions

Currently, this repo has two Workflows, a [Docker](/THM-ATLAS/vue-frontend/actions/workflows/docker-publish.yml) action which builds and publishes a container (the containers are no longer used, but this action is used to see if building the project fails). The second action is a [CodeQL](/THM-ATLAS/vue-frontend/actions/workflows/codeql.yml) analysis.

## Issues and pull requests

This repo provides some basic templates for issue creation. To ensure a continuously stable development branch, pull requests require at least one review before they can be merged. 