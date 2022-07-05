# Purpose

The [Usage](#usage) section of this page describes setting up and usage of the Frontend of ATLAS. Refer to the [internal structure](#internal-structure) section to learn more about how this project is structured and which (internal) features it offers. Github actions...

# Usage

## Installation

To be able to use ATLAS locally, first clone this repo as well as the [Backend repo](/THM-ATLAS/spring-backend). Set the environment variables for the Backend as explained in the Backends [README](THM-ATLAS/spring-backend/blob/development/README.md) and start the Backend.

To start the Frontend, you will need [Node.js](https://nodejs.org/en/) to use their package manager npm. Once installed, navigate to the project folder and run `npm install` to fetch all required dependencies used in the Frontend. Refer to the following sections for execution.

## Use in development

During development, npm offers the command `npm run serve`, which will host a live updating version of the Frontend at `localhost:3000`, provided this port is free and the config has not been modified. The host path will also be displayed in the console.

## Use for production

Refer to the Backend [README](THM-ATLAS/spring-backend/blob/development/README.md) for setup using the ATLAS Backend. To manually build the Frontend, use `npm run build`. Building the frontend either way will generate static HTML, CSS and JS files for hosting.

# Internal structure

## Files and folders

The core concept of this project is the separation of *Views* and *Components* (to learn more about components or other vue features, refer to their [Guide](https://vuejs.org/guide/essentials/component-basics.html). Views (stored in `/src/views/`) generally contain the base layout of a page, as well as navigation features like the navbar and footer. Navigation is also realised by components. The content of the page, often shown as a white box within a slightly darker background on the website, is comprised of at least one component. All components are stored in the `/src/components/` folder or its subfolders.

## Features

### Vuetify

### Axios

The project utilizes [Axios](/axios/axios) to communicate with the backend api. There are services defined in `/src/services/` for all api calls the backend offers which can be used within components and - not encouraged but possible - views.

### Themes

### I18n

### Routing

# Github features

## Actions

## Issues and pull requests
