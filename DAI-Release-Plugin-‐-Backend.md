### Installing and Configuring the Backend Plugin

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

4. Configure the release instance by adding the following to your app-config.yaml files**

   ```
   daiRelease:
     host: { HOST } #http://digital-ai.release.com:4516
     token: ${apiKey}
   ```
   ${apiKey} - Release API key

### Supported Version

The release plugin packages and provided steps are tested in the below versions.

Backstage version: <= 1.23.0

Backstage NPM package version: <= 0.5.11