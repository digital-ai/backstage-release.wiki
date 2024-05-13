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

### New Backend System - GITHUB Integration for Login with custom Sign-in Resolver

1. Add the below package.

```
yarn --cwd packages/backend add @backstage/plugin-catalog-backend-module-github
```

2. Update the following in packages/backend/src/index.ts

```diff
const backend = createBackend();
backend.add(import('@backstage/plugin-auth-backend'));
+ backend.add(import('@backstage/plugin-catalog-backend-module-github/alpha'));
- backend.add(import('@backstage/plugin-permission-backend-module-allow-all-policy'),);

3. Add customer sign in resolver in packages/backend/src/index.ts

```
import {authProvidersExtensionPoint, createOAuthProviderFactory} from '@backstage/plugin-auth-node';
import { githubAuthenticator } from '@backstage/plugin-auth-backend-module-github-provider';
import {getDefaultOwnershipEntityRefs} from "@backstage/plugin-auth-backend";
import {
  stringifyEntityRef,
} from '@backstage/catalog-model';

const customGithubSignInResolver = createBackendModule({
  pluginId: 'auth',
  moduleId: 'github-provider',
  register(reg) {
    reg.registerInit({
      deps: { providers: authProvidersExtensionPoint },
      async init({ providers }) {
        providers.registerProvider({
          // This ID must match the actual provider config, e.g. addressing
          // auth.providers.github means that this must be "github".
          providerId: 'github',
          // Use createProxyAuthProviderFactory instead if it's one of the proxy
          // based providers rather than an OAuth based one
          factory: createOAuthProviderFactory({
            authenticator: githubAuthenticator,
            async signInResolver({ result: { fullProfile } }, ctx) {
              const userId = fullProfile.username;
              if (!userId) {
                throw new Error(
                    `GitHub user profile does not contain a username`,
                );
              }
              const { entity } = await ctx.findCatalogUser({
                annotations: {
                  'digital.ai/email': 'test',
                },
              });
              const ownershipRefs = getDefaultOwnershipEntityRefs(entity);
              const userEntity = stringifyEntityRef({
                kind: 'User',
                name: userId,
                namespace: "default",
              });
              ownershipRefs.push(userEntity)

              // @ts-ignore
              return ctx.issueToken({
                claims: {
                  sub: userEntity,
                  ent: ownershipRefs
                },
              });
            },
          }),
        });
      },
    });
  },
});

backend.add(customGithubSignInResolver);
```

4. Add the provider configuration to your app-config.yaml under the root auth configuration: Remove/replace existing auth key if present

```
auth:
  # see https://backstage.io/docs/auth/ to learn about auth providers
  environment: development
  providers:
    github:
      development:
        clientId: Ov23liaadXXXXXnBjUrV
        clientSecret: 138030fe26e6cd1dXXXXX8d0cba7fd77eaf5f77
    # See https://backstage.io/docs/auth/guest/provider
    guest: {}
```

5. The following example for GitHub shows the additions needed to packages/app/src/App.tsx, and can be adapted to any of the built-in providers:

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
6. Add Github username in examples/org.yaml  file

```
---
# https://backstage.io/docs/features/software-catalog/descriptor-format#kind-user
apiVersion: backstage.io/v1alpha1
kind: User
metadata:
  name: guest
spec:
  memberOf: [guests]
---
# https://backstage.io/docs/features/software-catalog/descriptor-format#kind-user
apiVersion: backstage.io/v1alpha1
kind: User
metadata:
  name: releaseTest
  annotations:
    'digital.ai/email': test
spec:
  memberOf: [release-team]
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