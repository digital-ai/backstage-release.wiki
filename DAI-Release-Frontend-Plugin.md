### Installing and Configuring the Frontend Plugin
The frontend plugin needs to be added to your application. To do so:
1. Run the following command from the Backstage root directory:

   ```yarn --cwd packages/app add @digital-ai/plugin-dai-release```
2. Add the DaiReleasePage extension to your App.tsx:

   Modify your app routes in App.tsx to include the ReleaseHomePage component exported from the plugin, for example:

   ```diff
   // In packages/app/src/App.tsx
   + import {DaiReleasePage} from '@digital-ai/plugin-dai-release';

   const routes = (
        <FlatRoutes>
           {/* ...other routes */}
   +       <Route path="/dai-release" element={<DaiReleasePage/>}/>
    ```
3. Add Digital.ai Release to your app Sidebar:

   ```diff
   // In packages/app/src/components/Root/Root.tsx
   // ...
   + import {ReleaseSvgIcon} from '@digital-ai/plugin-dai-release'
   // ...

   // ...
   // Add it under a SidebarGroup. Eg
   export const Root =
      // ...
      <SidebarScrollWrapper>
          <SidebarItem icon={MapIcon} to="tech-radar" text="Tech Radar" />
   +      <SidebarItem icon={ReleaseSvgIcon} to="dai-release" text="digital.ai release" />
          // ...
   ```