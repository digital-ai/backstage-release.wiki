# Installation Prerequisites: [ Windows & Linux ]

* Need Unix-based operating system, such as Linux, MacOS or Windows Subsystem for Linux.
* An account with elevated rights to install the dependencies.

* Install required: 
   * Install node: support node version >=18 [ try v18.18.2 ] Note: with node v20 → node-modules not created in windows and linux
   * npm version 9.8.1
   * yarn version 1.22.19 → npm i yarn@1.22.19
   * Docker and Git
   * If the system is not directly accessible over your network the following ports need to be opened: 3000, 7007.
   * Install PostgreSQL [ Backstage support in-memory database, its not recommended, because on each app restart the data will be cleared]
   * Install npx : npm i npx → npx used for building project

## Installing Backstage:

To install Backstage application use the command

`npx @backstage/create-app@latest`

Note: If this fails on the yarn install step, it's likely that you will need to install some additional dependencies which are used to configure isolated-vm. You can find out more in their requirements section https://github.com/laverdet/isolated-vm#requirements , and then run yarn install manually again after you've completed those steps.

When we are running the above command we will get the prompt to enter the application name.

## Database Setup:

As of now BacBackstage supportesBackstage supports in-memory and postgres
Postgres config setup in app-config.yaml [ we need to use .env in PROD setup with {} for credentials]

<img width="594" alt="image-20231207-104808" src="https://github.com/digital-ai/backstage-release/assets/5483121/db812d3d-bb01-4ed2-8c8b-e1b48003fd5e">


From the above configuration while backstage backend startup databases will be created. As we already know most components are plugin in backstage. So for each component seperate database will be created.  

Initially these are the databases will be created auth, scaffolder, catalog and search.

<img width="256" alt="image-20231207-105815" src="https://github.com/digital-ai/backstage-release/assets/5483121/209bd1fb-d333-44a6-b0dc-e88d20a447f8">


If we want keep all those db’s in one schema we need use this propery under backend.

pluginDivisionMode: schema   refer: https://backstage.io/docs/tutorials/switching-sqlite-postgres#using-a-single-database