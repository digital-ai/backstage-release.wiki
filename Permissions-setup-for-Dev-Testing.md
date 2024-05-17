### Permissions setup for Legacy Backend System

1. Enable service to service authentication. Add the following in app-config.yaml

```
backend:
  auth:
    keys:
    - secret: ${BACKEND_SECRET}
```	
	
Create BACKEND_SECRET using the below command

```
node -p 'require("crypto").randomBytes(24).toString("base64")'
```

2. Switch out the following line in your backend setup at packages/backend/src/index.ts. Remove the already tokenmanager line and the below line

```
- const tokenManager = ServerTokenManager.noop();
+ const tokenManager = ServerTokenManager.fromConfig(config, { logger: root });
```

3. If we have done [GITHUB Integrations for Login](https://github.com/digital-ai/backstage-release/wiki/GITHUB-Integrations-for-Login#old-backend-system---github-integration-for-login) already for old backend system, then in packages/backend/src/plugins/auth.ts file we need to do the following changes 

```
import {DEFAULT_NAMESPACE, stringifyEntityRef} from "@backstage/catalog-model";

//..
      github: providers.github.create({
        signIn: {
          async resolver(_, ctx) {
            const { entity } = await ctx.findCatalogUser({
              annotations: {
                'digital.ai/email': 'test',
              },
            });
            const accessToken = _.result.accessToken
            const ownershipRefs = getDefaultOwnershipEntityRefs(entity);
            const userEntity = stringifyEntityRef({
              kind: 'User',
              name: _.profile.displayName,
              namespace: "default",
            });
            ownershipRefs.push(userEntity)

            // @ts-ignore
            return ctx.issueToken({
              claims: {
                sub: userEntity,
                ent: ownershipRefs,
                authToken: accessToken,
              },
            });
          },
          // resolver: providers.github.resolvers.usernameMatchingUserEntityName(),
        },
      }),
```

4. Add the below package. Ignore if already added.

```
yarn --cwd packages/backend add @backstage/plugin-permission-backend
```

5. Create packages/backend/src/plugins/permission.ts

```
import { createRouter } from '@backstage/plugin-permission-backend';
import {
    AuthorizeResult,
    PolicyDecision,
    isPermission
} from '@backstage/plugin-permission-common';
import {PermissionPolicy, PolicyQuery} from '@backstage/plugin-permission-node';
import { Router } from 'express';
import { PluginEnvironment } from '../types';
import {
    BackstageIdentityResponse
} from '@backstage/plugin-auth-node';

import {
    daiReleaseViewPermission
} from "@digital-ai/plugin-dai-release-common";

// @ts-ignore
class TestPermissionPolicy implements PermissionPolicy {
    async handle(
        request: PolicyQuery,
        user?: BackstageIdentityResponse,
    ): Promise<PolicyDecision> {
		 
		if (isPermission(request.permission, daiReleaseViewPermission)) {
			  if (
				user?.identity.ownershipEntityRefs.includes(
				  'user:default/guest',
				)
			  ) {
				return { result: AuthorizeResult.ALLOW };
			  }
			  return { result: AuthorizeResult.DENY };
			}

        return { result: AuthorizeResult.ALLOW };
    }
}

// @ts-ignore
export default async function createPlugin(
    env: PluginEnvironment,
): Promise<Router> {
    return await createRouter({
        config: env.config,
        logger: env.logger,
        discovery: env.discovery,
        policy: new TestPermissionPolicy(),
        identity: env.identity,
    });
}
```

6. Configure permissions in \packages\backend\src\index.ts

```
// packages/backend/src/index.ts
import permission from './plugins/permission';
// ...
async function main() {
  // ...
  // Add this line under the other lines that follow the useHotMemoize pattern
  const permissionEnv = useHotMemoize(module, () => createEnv('permission'));
  // ...
  // Insert this line under the other lines that add their routers to apiRouter in the same way
  apiRouter.use('/permission', await permission(permissionEnv));
```

7. Enable permission in backstage. Add the following in app-config.yaml

```
permission:
  enabled: true
```

### Permissions setup for New Backend System

1. Add the below package. Ignore if already added.

```
yarn --cwd packages/backend add @backstage/plugin-permission-backend
```

2. Update the following in packages/backend/src/index.ts

```diff
const backend = createBackend();
backend.add(import('@backstage/plugin-auth-backend'));
- backend.add(import('@backstage/plugin-permission-backend-module-allow-all-policy'),);

```

3. Add permission policy in packages/backend/src/index.ts

```
import { createBackendModule } from '@backstage/backend-plugin-api';
import {
  PolicyDecision,
  AuthorizeResult,
  isPermission
} from '@backstage/plugin-permission-common';
import {
  PermissionPolicy,
  PolicyQuery,
} from '@backstage/plugin-permission-node';
import { policyExtensionPoint } from '@backstage/plugin-permission-node/alpha';
import {
    catalogConditions,
    createCatalogConditionalDecision,
} from '@backstage/plugin-catalog-backend/alpha';
import {
    daiReleaseViewPermission
} from "@digital-ai/plugin-dai-release-common";
import {
    catalogEntityDeletePermission,
} from '@backstage/plugin-catalog-common/alpha';

// ...
class CustomPermissionPolicy implements PermissionPolicy {
  async handle(
      request: PolicyQuery,
      user?: BackstageIdentityResponse,
  ): Promise<PolicyDecision> {

    if (isPermission(request.permission, daiReleaseViewPermission)) {
      if (
          user?.identity.ownershipEntityRefs.includes(
              'group:default/backstage-admins',
          )
      ) {
        return { result: AuthorizeResult.ALLOW };
      }
      return { result: AuthorizeResult.DENY };
    }

    return {
      result: AuthorizeResult.ALLOW,
    };
  }
}

const customPermissionBackendModule = createBackendModule({
  pluginId: 'permission',
  moduleId: 'custom-policy',
  register(reg) {
    reg.registerInit({
      deps: { policy: policyExtensionPoint },
      async init({ policy }) {
        policy.setPolicy(new CustomPermissionPolicy());
      },
    });
  },
});

backend.add(customPermissionBackendModule);
// ...
```

4. Enable permission in backstage. Add the following in app-config.yaml

```
permission:
  enabled: true
```

### Secure digital.ai release menu and routes

[Enabling permissions](https://github.com/digital-ai/backstage-release/wiki/Enabling-Permissions) for release plugin