The DAI release plugin supports the permissions framework, the following sections outline how you can use them with the assumption that you have the permissions framework setup and working.

Note: These sections are intended as guidance and are completely optional. The dai-release plugin will work with the permission framework off or on without any specific policy setup.

### Secure Sidebar Option

To use the permission framework to secure the Digital.ai Release sidebar option you'll want to do the following:

1. Add the @digital-ai/plugin-dai-release-common package to your frontend app:

```
yarn --cwd packages/app add @digital-ai/plugin-dai-release-common
```

2. Add permission to your sidebar

```
// In packages/app/src/components/Root/Root.tsx file
import { daiReleaseViewPermission } from '@digital-ai/plugin-dai-release-common';
import { RequirePermission } from '@backstage/plugin-permission-react';

-   <SidebarItem icon={ReleaseSvgIcon} to="dai-release" text="Digital.ai Release" />
+   <RequirePermission permission={daiReleaseViewPermission} errorPage={<></>}>
+     <SidebarItem icon={ReleaseSvgIcon} to="dai-release" text="Digital.ai Release" />
+   </RequirePermission>
```

### Secure the dai-release Route

1. Add the @digital-ai/plugin-dai-release-common package to your frontend app (skip this step if you've already done this):
```
yarn --cwd packages/app add @digital-ai/plugin-dai-release-common
```

2. Add permissions to your dai-release route

```
// In packages/app/src/App.tsx
import { daiReleaseViewPermission } from '@digital-ai/plugin-dai-release-common';

-   <Route path="/dai-release" element={<DaiReleasePage />} />
+   <Route path="/dai-release" element={
+     <RequirePermission permission={daiReleaseViewPermission} errorPage={<h2>Permission Denied: Unauthorized to access the Backstage Release plugin</h2>}>
+       <DaiReleasePage/>
+     </RequirePermission>
+     }
+   />
```

### Permission Policy - Legacy Backend

1.	Add the @digital-ai/plugin-dai-release-common package to your backend app

```
yarn --cwd packages/backend add @digital-ai/plugin-dai-release-common
```

2. Here is an example permission policy that you might use to secure the Digital.ai Release plugin:

```
// In packages/backend/src/plugins/permission.ts
import { daiReleaseViewPermission } from "@digital-ai/plugin-dai-release-common";

class TestPermissionPolicy implements PermissionPolicy {
  async handle(request: PolicyQuery): Promise<PolicyDecision> {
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
    return { result: AuthorizeResult.ALLOW };
  }
}
```

Note: The group "group:default/backstage-admins" is simply an example and might not exist. You can point this to any group you have in your catalog instead.

### Permission Policy - New Backend System

1. Here is an example permission policy in packages/backend/src/index.ts

```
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

Note: The group "group:default/backstage-admins" is simply an example and might not exist. You can point this to any group you have in your catalog instead.

### [Permissions setup for Dev Testing](https://github.com/digital-ai/backstage-release/wiki/Permissions-setup-for-Dev-Testing)

If you would like to test permissions in local backstage follow the below link.

[Developer Setup](https://github.com/digital-ai/backstage-release/wiki/Permissions-setup-for-Dev-Testing)
