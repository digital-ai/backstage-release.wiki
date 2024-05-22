### Installing and Configuring the Backend Plugin ‐ Legacy

1. Run the following command from the Backstage root directory: 

   ```yarn --cwd packages/backend add @digital-ai/plugin-dai-release-backend```

2. Create plugin file for deploy backend in the packages/backend/src/plugins/ directory

```
// packages/backend/src/plugins/dai-release.ts
import { createRouter } from "@digital-ai/plugin-dai-release-backend";
import { Router } from 'express';
import { PluginEnvironment } from '../types';

export default async function createPlugin(
    env: PluginEnvironment,
): Promise<Router> {
    // Here is where you will add all of the required initialization code that
    // your backend plugin needs to be able to start!

    // The env contains a lot of goodies, but our router currently only
    // needs a logger
    return await createRouter({
        logger: env.logger,
        config: env.config,
	permissions: env.permissions
    });
}

```

3. Modify your backend router to expose the APIs for release backend.

```
// packages/backend/src/index.ts
import daiRelease from './plugins/dai-release';
// ...
async function main() {
  // ...
  // Add this line under the other lines that follow the useHotMemoize pattern
  const daiReleaseEnv = useHotMemoize(module, () => createEnv('dai-release'));
  // ...
  // Insert this line under the other lines that add their routers to apiRouter in the same way
  apiRouter.use('/dai-release', await daiRelease(daiReleaseEnv));
```

4. Configure the Release instance by adding the following to your app-config.yaml files.

 **Tip:** Release plugin supports multi instance integration option. All values are mandatory, and if any of the keys or values are missing, the application fails to start.

For single instance setup:

```
daiRelease:
   instances:
      - displayName: {name-of-first-instance} #
        host: {host-of-first-instance} #http://digital-ai-1.release.com:4516
        token: {token-of-first-instance}
```
For multi instance setup:

```
daiRelease:
   instances:
      - displayName: {name-of-first-instance} #
        host: {host-of-first-instance} #http://digital-ai-1.release.com:4516
        token: {token-of-first-instance}
      - displayName: {name-of-second-instance}
        host: {host-of-second-instance} #http://digital-ai-2.release.com:4516
        token: {token-of-second-instance}
```
**Configuration Details:**
* `displayName`: is used to display in UI for choosing instance.
* `host`: is your release application host.
* `token`: You must set an environment variable for your release application's API token. Create an account with read permissions and use the token from that account.

**Supported Version**

The release plugin packages and provided steps are tested in the below versions.

Backstage version: <= 1.23.0

Backstage NPM package version: <= 0.5.11

### Installing and Configuring the Backend Plugin - New Backend System

1. Run the following command from the Backstage root directory: 

   ```yarn --cwd packages/backend add @digital-ai/plugin-dai-release-backend```

2. Add plugin to backend system

The Dai Release backend plugin has support for the new backend system, here's how you can set that up:

In your **packages/backend/src/index.ts** make the following changes:

```
  import { createBackend } from '@backstage/backend-defaults';

  const backend = createBackend();

  // ... other feature additions

+ backend.add(import('@digital-ai/plugin-dai-release-backend'));

  backend.start();

```

3. Configure the Release instance by adding the following to your app-config.yaml files.

 **Tip:** Release plugin supports multi instance integration option. All values are mandatory, and if any of the keys or values are missing, the application fails to start.

For single instance setup:

```
daiRelease:
   instances:
      - displayName: {name-of-first-instance} #
        host: {host-of-first-instance} #http://digital-ai-1.release.com:4516
        token: {token-of-first-instance}
```
For multi instance setup:

```
daiRelease:
   instances:
      - displayName: {name-of-first-instance} #
        host: {host-of-first-instance} #http://digital-ai-1.release.com:4516
        token: {token-of-first-instance}
      - displayName: {name-of-second-instance}
        host: {host-of-second-instance} #http://digital-ai-2.release.com:4516
        token: {token-of-second-instance}
```
**Configuration Details:**
* `displayName`: is used to display in UI for choosing instance.
* `host`: is your release application host.
* `token`: You must set an environment variable for your release application's API token. Create an account with read permissions and use the token from that account.

**Supported Version**

The release plugin packages and provided steps are tested in the below versions.

Backstage version: >= 1.24.0

Backstage NPM package version: >= 0.5.12
