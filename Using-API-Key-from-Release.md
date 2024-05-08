Before you can use the Release plugin for Backstage, certain prerequisites need to be met within the Digital.ai Release.

These involve creating a new API access token. For example,

1. Login as admin or any user and create an access token with “Audit data” permission.

![image](https://github.com/digital-ai/backstage-release/assets/88083340/e4aea945-f0eb-43e6-bf8b-1703cf04cff5)

![image](https://github.com/digital-ai/backstage-release/assets/88083340/376c2256-64bf-42f3-bd96-5619a87b849a)
 
2. Alternatively, Create a new user in Digital.ai Release for Backstage. For example, ‘backstage-user’.

![image](https://github.com/digital-ai/backstage-release/assets/88083340/9810b25f-50fa-475a-b93d-4e79e6b62ce4)
 
3. Create a new tole “backstage-role” and add principal “backstage-user”

![image](https://github.com/digital-ai/backstage-release/assets/88083340/90174bb1-e20d-44f4-9f73-a4d91a8e79a5)
 
4. Assign “Audit data” permission to “backstage-role”

![image](https://github.com/digital-ai/backstage-release/assets/88083340/b321b915-19ed-467c-bbba-dee759868975)
 
5. Login as “backstage-user” and create an Access token with all permissions.
 
![image](https://github.com/digital-ai/backstage-release/assets/88083340/297cf606-ccec-4551-9636-0c8c7c3bba2a)

![image](https://github.com/digital-ai/backstage-release/assets/88083340/ecf911ae-5eb0-461d-9f75-1b4800e7123d)

Use the Access token generated as release API key in backstage