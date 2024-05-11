### Create Github client id and secret

   Generating Github Client ID and secret

   Go to Github -> Settings -> Developer Settings -> OAuth Apps -> New OAuth App

   ![image](https://github.com/digital-ai/backstage-release/assets/88083340/d10f4f32-8144-408d-ad40-c891eacd8261)

   ![image](https://github.com/digital-ai/backstage-release/assets/88083340/dd2653c8-6c0b-428f-9196-43729a5cb5b5)

   Register application and we get client ID

   ![image](https://github.com/digital-ai/backstage-release/assets/88083340/2c457c8b-0639-4f85-9b25-6f6ff5ad74c0)

   Generate a new client secret
   
   ![image](https://github.com/digital-ai/backstage-release/assets/88083340/c7b9f0db-0d6a-46ce-b79d-f8915e34e3fa)

   Note down the client ID and secret.

### Old Backend System - GITHUB Integration for Login

1. Add the provider configuration to your app-config.yaml under the root auth configuration: Remove/replace existing auth key if present

```
auth:
  # see https://backstage.io/docs/auth/ to learn about auth providers
  environment: development
  providers:
    github:
      development:
        clientId: Ov23liXXXXXXXLnBjUrV
        clientSecret: 138030fe26eXXXXXXXXc8e8d0cba7fd77eaf5f77
```
	
2. The following example for GitHub shows the additions needed to packages/app/src/App.tsx, and can be adapted to any of the built-in providers:

```
import { SignInPage } from '@backstage/core-components';
import { githubAuthApiRef } from '@backstage/core-plugin-api';

const app = createApp({
  components: {
    SignInPage: props => (
      <SignInPage
        {...props}
        auto
        provider={{
          id: 'github-auth-provider',
          title: 'GitHub',
          message: 'Sign in using GitHub',
          apiRef: githubAuthApiRef,
        }}
      />
    ),
  },
// ..
});
```

### New Backend System - GITHUB Integration for Login

1. Update the following in packages/backend/src/index.ts

```diff
const backend = createBackend();
backend.add(import('@backstage/plugin-auth-backend'));
+ backend.add(import('@backstage/plugin-auth-backend-module-github-provider'));
- backend.add(import('@backstage/plugin-permission-backend-module-allow-all-policy'),);
```

2. Add the provider configuration to your app-config.yaml under the root auth configuration: Remove/replace existing auth key if present

```
auth:
  # see https://backstage.io/docs/auth/ to learn about auth providers
  environment: development
  providers:
    github:
      development:
        clientId: Ov23liaadXXXXXnBjUrV
        clientSecret: 138030fe26e6cd1dXXXXX8d0cba7fd77eaf5f77
        signIn:
          resolvers:
            - resolver: usernameMatchingUserEntityName
    # See https://backstage.io/docs/auth/guest/provider
    guest: {}
```
	
3. The following example for GitHub shows the additions needed to packages/app/src/App.tsx, and can be adapted to any of the built-in providers:

```
import { SignInPage } from '@backstage/core-components';
import { githubAuthApiRef } from '@backstage/core-plugin-api';

const app = createApp({
  components: {
    SignInPage: props => (
      <SignInPage
        {...props}
        providers={[
          'guest',
          {
            id: 'github-auth-provider',
	    title: 'GitHub',
	    message: 'Sign in using GitHub',
	    apiRef: githubAuthApiRef
	  },
        ]}
      />
    ),
  },
// ..
});
```

4. Add Github username in examples/org.yaml  file


```
---
# https://backstage.io/docs/features/software-catalog/descriptor-format#kind-user
apiVersion: backstage.io/v1alpha1
kind: User
metadata:
  name: <<GITHUB_USERNAME>>
spec:
  memberOf: [guests]
---
# https://backstage.io/docs/features/software-catalog/descriptor-format#kind-group
apiVersion: backstage.io/v1alpha1
kind: Group
metadata:
  name: guests
spec:
  type: team
  children: []
```