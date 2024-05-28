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

As of now Backstage supports in-memory and postgres
Postgres config setup in app-config.yaml [ we need to use .env in PROD setup with {} for credentials]

<img width="594" alt="image-20231207-104808" src="https://github.com/digital-ai/backstage-release/assets/5483121/db812d3d-bb01-4ed2-8c8b-e1b48003fd5e">


From the above configuration while backstage backend startup databases will be created. As we already know most components are plugin in backstage. So for each component seperate database will be created.  

Initially these are the databases will be created auth, scaffolder, catalog and search.

<img width="256" alt="image-20231207-105815" src="https://github.com/digital-ai/backstage-release/assets/5483121/209bd1fb-d333-44a6-b0dc-e88d20a447f8">


If we want keep all those db’s in one schema we need use this propery under backend.

pluginDivisionMode: schema   refer: https://backstage.io/docs/tutorials/switching-sqlite-postgres#using-a-single-database

## Set Enviroment Variable:

In app-config-*.yaml  files we have `${...}` variables. 

ex: 
<img width="352" alt="image-20240123-070611" src="https://github.com/digital-ai/backstage-release/assets/5483121/3c1bbcae-442f-4d7c-9abc-566814fa7a89">


to get the values of `POSTGRES_HOST` and etc, we can use “env-cmd” package from npm.

Steps: 
  1. to install env-cmd do 
    `yarn add env-cmd -W`

  2. create .env file in root of backstage application and add the key and values.
     ex 
<img width="395" alt="image-20240123-071111" src="https://github.com/digital-ai/backstage-release/assets/5483121/1a82cdf9-df3a-422b-8a31-f8723ec35d68">

  3. If we want to run directly using yarn dev command follow the below command. 
     `env-cmd -f .env yarn dev`

  4. If we have different environment files change the file name → 
     `env-cmd -f .env-prod yarn dev`

  5. If we want to set environment variable for any yarn command make prefix with `env-cmd -f .env`

## Set SSL - https for backstage
1. Need crt and key for to enable https
2. In app-config.*.yaml file certificate details should be mentioned in 2 places. Under "app" and "backend"

```

app:
  title: Scaffolded Backstage App
  baseUrl: ${APP_BASEURL}
  https:
    certificate:
      cert: ${HTTPS_CERT_PATH}
      key:  ${HTTPS_KEY_PATH}

```

```
backend:
  https:
    certificate:
      cert:
        $file: ${HTTPS_CERT_PATH}
      key:
        $file: ${HTTPS_KEY_PATH}

```

here `HTTPS_CERT_PATH` and `HTTPS_KEY_PATH` are the environment variabled contains the ssl certificate path.


## SSO Setup: [ POC: Gary Clow]

Backstage supports many authentication providers [Authentication in Backstage | Backstage Software Catalog and Developer Platform](https://backstage.io/docs/auth/#built-in-authentication-providers) 

We have used Microsoft Azure as authentication provider. Followed this doc [Microsoft Azure Authentication Provider | Backstage Software Catalog and Developer Platform](https://backstage.io/docs/auth/microsoft/provider) 

All the authentication provider codes are in `core-plugin-api` package. 

To setup backstage details in Azure share this doc [Microsoft Azure Authentication Provider | Backstage Software Catalog and Developer Platform](https://backstage.io/docs/auth/microsoft/provider#configure-app-registration-on-azure)  with SSO setup team. We need to provide

### Redirect URI: 
`https://your-backstage.com/api/auth/microsoft/handler/frame` (for local dev, typically `http://localhost:7007/api/auth/microsoft/handler/frame`)

Redirect URI will be configured in Azure and they will provide the below keys taken from Azure Portal 

* `clientId`: Application (client) ID, found on App Registration > Overview
* `clientSecret`: Secret, found on App Registration > Certificates & secrets
* `tenantId`: Directory (tenant) ID, found on App Registration > Overview
* `domainHint` (optional): Typically the same as `tenantId`. Leave blank if your app registration is multi tenant. When specified, this reduces login friction for users with accounts in multiple tenants by automatically filtering away accounts from other tenants.

We need to add the auth provider information in app-config.*.yaml under `auth.providers`

![image](https://github.com/digital-ai/backstage-release/assets/5483121/cf8837de-564a-4b20-8e03-4c81d0abd2e3)


We can add Microsoft Azure as login provider in Backstage frontend. To add the provider to the frontend, add the `microsoftAuthApiRef` reference and `SignInPage`

In `packages/app/src/App.tsx` file add the below code under `createApp`

```
components: {
    SignInPage: props => (
        <SignInPage
            {...props}
            providers={[
                'guest',
                {
                    id: 'microsoft-auth-provider',
                    title: 'Microsoft',
                    message: 'Sign in using Microsoft',
                    apiRef: microsoftAuthApiRef,
                },
            ]}
        />
    ),
}
```

after this change we will get the signin page like this 

<img width="954" alt="image-20231220-090710" src="https://github.com/digital-ai/backstage-release/assets/5483121/95bde885-b5ae-4630-981c-1d48745dcead">

Auth Microsoft provider code needs to be added in backend.
https://backstage.io/docs/backend-system/building-backends/migrating/#the-auth-plugin

in file `packages/backend/src/index.ts`

```
const backend = createBackend();
backend.add(import('@backstage/plugin-auth-backend'));
backend.add(import('@backstage/plugin-auth-backend-module-microsoft-provider'));
```

If you want to add custom resolver use the below code instead of adding `@backstage/plugin-auth-backend-module-microsoft-provider`

in file ` /home/backstage/dai-backstage/packages/backend/src/index.ts `

```

const customAuth = createBackendModule({
    // This ID must be exactly "auth" because that's the plugin it targets
    pluginId: 'auth',
    // This ID must be unique, but can be anything
    moduleId: 'custom-auth-provider',
    register(reg) {
        reg.registerInit({
            deps: { providers: authProvidersExtensionPoint },
            async init({ providers }) {
                providers.registerProvider({
                    providerId: 'microsoft',
                    factory: createOAuthProviderFactory({
                        authenticator: microsoftAuthenticator,
                        async signInResolver({profile}, ctx) {
                            if (!profile.email) {
                                throw new Error(
                                    'Login failed, user does not contain an email',
                                );
                            }
                            const [localPart] = profile.email.split('@');

                            const userEntityRef = stringifyEntityRef({
                                kind: 'User',
                                name: localPart,
                                namespace: DEFAULT_NAMESPACE,
                            });

                            return ctx.issueToken({
                                claims: {
                                    sub: userEntityRef,
                                    ent: [userEntityRef],
                                }
                            })
                        },
                    }),
                });
            },
        });
    },
});
backend.add(customAuth);


```

--------------------------------------------------------------------------------------------------------------------------------------------------------

### *Deploy plugin installation step:

####_The following section helps you add the Digital.ai Deploy backend plugin._

#### Prerequisites
You need to set up the [Dai Deploy backend plugin](https://www.npmjs.com/package/@digital-ai/plugin-dai-deploy-backend) first before installing deploy frontend.

1. Run the following command from the Backstage root directory:

```
yarn --cwd packages/backend add @digital-ai/plugin-dai-deploy-backend
```

2 In `packages/backend/src/index.ts` make the following changes:

![image](https://github.com/digital-ai/backstage-release/assets/5483121/e77d8f05-e779-4313-a6df-1c09aae6a804)

add this line in as referred in above image 

```
backend.add(import('@digital-ai/plugin-dai-deploy-backend'));
```

3. Configure the deploy instance by adding the following to your app-config.yaml files.
```
daiDeploy:
  host: ${deploy-instance-url} #http://deploy-hostname:4516
  username: ${username}
  password: ${password}
```
Note: username and password must be set as environment variables.

#### _The following section helps you add the Digital.ai Deploy frontend plugin_

##### 1. Run the following command from the Backstage root directory:

```
yarn --cwd packages/app add @digital-ai/plugin-dai-deploy
```

##### 2. Add the DaiDeployEntityDeploymentsContent extension to your entity pages:

```
// For example in the CI/CD section
// packages/app/src/components/catalog/EntityPage.tsx
import {
  DaiDeployEntityDeploymentsContent
} from '@digital-ai/plugin-dai-deploy';

const cicdContent = (
  <EntitySwitch>
    // ...
    <EntitySwitch.Case>
        <DaiDeployEntityDeploymentsContent />
    </EntitySwitch.Case>
    // ...
  </EntitySwitch>

// For example to create a new section "Deploy" in entity page
// packages/app/src/components/catalog/EntityPage.tsx
import {
  DaiDeployEntityDeploymentsContent
} from '@digital-ai/plugin-dai-deploy';

const serviceEntityPage = (
  <EntityLayout>
// ...
<EntityLayout.Route path="/deploy" title="Deploy">
      	<DaiDeployEntityDeploymentsContent />
               </EntityLayout.Route>
// ...
  </EntityLayout>

const websiteEntityPage = (
  <EntityLayout>
// ...
<EntityLayout.Route path="/deploy" title="Deploy">
      <DaiDeployEntityDeploymentsContent />
    </EntityLayout.Route>
// ...
  </EntityLayout>
```


#####   3. Add an annotation to your catalog-info.yaml files. For example
```yaml
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  # ...
  annotations:
     dai-deploy/ci-id: '<ci-name>'
spec:
  type: service
  # ...
```
Note: ci-name is your application name in Deploy.

--------------------------------------------------------------------------------------------------------------------------------------------------------

### *Release plugin installation step:

#### _The following section helps you add the Digital.ai Release backend plugin._

#### Prerequisites
You need to set up the [Dai Release backend plugin](https://www.npmjs.com/package/@digital-ai/plugin-dai-release-backend) first before installing deploy frontend.

1. Run the following command from the Backstage root directory:

```
yarn --cwd packages/backend add @digital-ai/plugin-dai-release-backend
```

2 In `packages/backend/src/index.ts` make the following changes:

```
  import { createBackend } from '@backstage/backend-defaults';

  const backend = createBackend();

  // ... other feature additions

  backend.add(import('@digital-ai/plugin-dai-release-backend'));

  backend.start();
```

3. Configure the deploy instance by adding the following to your app-config.yaml files.

The Dai Release plugin requires the following YAML to be added to your `app-config.yaml`:
Dai Release plugin supports Digital-ai Release multi instance integration option.
***Note: all values are mandatory, if any of the keys or values not entered application startup will fail

For single instance setup:
```yaml
daiRelease:
   instances:
      - name: {name-of-first-instance} #
        host: {host-of-first-instance} #http://digital-ai-1.release.com:4516
        token: {token-of-first-instance}
```
For multi instance setup:
```yaml
daiRelease:
   instances:
      - name: {name-of-first-instance} #
        host: {host-of-first-instance} #http://digital-ai-1.release.com:4516
        token: {token-of-first-instance}
      - name: {name-of-second-instance}
        host: {host-of-second-instance} #http://digital-ai-2.release.com:4516
        token: {token-of-second-instance}
```

Configuration Details:

- `name` will be used to display in UI for instance choosing
- `host` will be your release application host.
- `token` environment variable must be set, that is your release application api token. Create an account with read permission and use that.


#### _The following section helps you add the Digital.ai Release frontend plugin._

1. Run the following command from the Backstage root directory:

```shell
yarn --cwd packages/app add @digital-ai/plugin-dai-release
```

2. Add the `DaiReleasePage` extension to your `App.tsx`:

Modify your app routes in `App.tsx` to include the `ReleaseHomePage` component exported from the plugin, for example:

```tsx
// In packages/app/src/App.tsx
import {DaiReleasePage} from '@digital-ai/plugin-dai-release';

const routes = (
     <FlatRoutes>
        {/* ...other routes */}
        <Route path="/dai-release" element={<DaiReleasePage/>}/>
```

3. Add Digital.ai Release to your app Sidebar in file `/home/backstage/dai-backstage/packages/app/src/components/Root/Root.tsx`:

```
import {ReleaseSvgIcon} from '@digital-ai/plugin-dai-release';

<SidebarItem icon={ReleaseSvgIcon} to="dai-release" text="Dai Release" />
```

### Run the backstage app:
1. In package.json we can see all the application run commands. 
2. In root directory we have .env file with environment variables, this env-cmd package used to load the values into the application yaml. 
3. To run the application use 
```
yarn run dev
```
4. If you want to use .env file use the below command
`env-cmd -f .env ` as prefix in run command

```
env-cmd -f .env yarn run dev
```

5. To start,stop, restart backstage as service use the below commands

to start  
```
sudo systemctl start backstage
```

to stop 
```
sudo systemctl stop backstage
```

to restart 
```
sudo systemctl restart backstage
```

##### Backstage service file path ```/etc/systemd/system/backstage.service```

## Upgrade the Deploy and Release Plugin

1. To upgrade frontend or backend or common plugin in Deploy or Release use the below command.

#### Backend: Deploy or Release

```
yarn --cwd packages/backend add @digital-ai/plugin-dai-deploy-backend@{MENTION-LATEST-VERSION}
```

```
yarn --cwd packages/backend add @digital-ai/plugin-dai-release-backend@{MENTION-LATEST-VERSION}
```
{MENTION-LATEST-VERSION} replace with required plugin version. 

#### Frontend: Deploy or Release

```
yarn --cwd packages/app add @digital-ai/plugin-dai-deploy@{MENTION-LATEST-VERSION}
```

```
yarn --cwd packages/app add @digital-ai/plugin-dai-release@{MENTION-LATEST-VERSION}
```
{MENTION-LATEST-VERSION} replace with required plugin version. 


2. If any code update required do that as per the details mentioned in the document.


#### TODO:
Backstage upgrade
