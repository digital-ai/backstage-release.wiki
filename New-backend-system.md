### Installing and Configuring the Backend Plugin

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

3. Configure the release instance by adding the following to your app-config.yaml files**

   ```
   daiRelease:
     host: { HOST } #http://digital-ai.release.com:4516
     token: ${apiKey}
   ```
   ${apiKey} - Release API key

### Supported Version

The release plugin packages and provided steps are tested in the below versions.

Backstage version: >= 1.24.0

Backstage NPM package version: >= 0.5.12

