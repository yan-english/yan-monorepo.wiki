# Authentication
- Apply access token & refresh token mechanism
## How to it works?
- Step 1: After the user login successfully, the server will return access token & refresh token in the response. FE side will store both tokens (in local storage or cookie...)
- Step 2: Each API request behind FE will attach the access token in the header and then call API.
- Step 3: If the server responded with HTTP status 401 and message: "Token has expired", FE need to call API `/refresh-token` using the refresh token. The server will return new both access token and refresh token.

# Authorization
- Apply Role-based access control.

In the database, create new tables:
- user
- role
- permission
- user_role (intermediary table between user and role)
- role_permission (intermediary table between role and permission)

We need to create new feature to create/edit/delete role (in the UI)
## Flow interact between FE and BE for permission
Noted: Permission include Client permissions and Server permisstion.
- Client permissions meaning which feature can be display on the UI.
- Server permission meaning which API can be access to the server. 

For example:
``` typescript
MANAGE_ROLES: {
    name: 'Manage Roles',
    description: 'Allows user to create, update, and delete roles',
    clientPermissions: ['VIEW_ROLE_PAGE', 'EDIT_ROLE', 'DELETE_ROLE'],
    serverEndpoints: [
      'POST /api/roles',
      'PUT /api/roles/:id',
      'DELETE /api/roles/:id',
      'GET /api/roles'
    ]
  },
```
1. Login
- User entered login information in the UI, FE send login request to BE.
- BE verify and then create a token and response to FE.
- FE receive token and store it in local storage or cookie or etc.
2. Get permissions information
- After login success, FE call an API get user detail information (include info + permissions of the user) eg: `/api/users/me`
- BE will return user infor and list permissions of the user.
3. Store permissions on FE
- FE can store permissions info to state (maybe React Context...)
4. Use permission on FE
- We can create PermissionGate and usePermissions hook to verify and display/hidded feature based on the permissions.
5. Send request from FE to BE
- Each request from FE will attach token in the header.
- BE will decode this token to get user infor.
6. Verify from BE.
- Create a middleware to verify token and verify permission.
- Consider use caching to verify permission (avoid query in the DB)

## Example code
1. Create React hooks and components to verify the permissions
- usePermissions
```typescript
import { useContext } from 'react';
import { AuthContext } from '../context/AuthContext';
import { PERMISSIONS } from '../../../shared/permissions';

export function usePermissions() {
  const { user } = useContext(AuthContext);

  function hasPermission(permission: keyof typeof PERMISSIONS) {
    return user?.permissions.includes(permission) ?? false;
  }

  function hasClientPermission(clientPermission: string) {
    return user?.permissions.some(permission => 
      PERMISSIONS[permission].clientPermissions.includes(clientPermission)
    ) ?? false;
  }

  return { hasPermission, hasClientPermission };
}
```
- PermissionGate
``` typescript
import React from 'react';
import { usePermissions } from '../hooks/usePermissions';

interface PermissionGateProps {
  clientPermission: string;
  children: React.ReactNode;
}

export function PermissionGate({ clientPermission, children }: PermissionGateProps) {
  const { hasClientPermission } = usePermissions();

  if (!hasClientPermission(clientPermission)) {
    return null;
  }

  return <>{children}</>;
}
```
- Use in the component
``` typescript
import React from 'react';
import { PermissionGate } from './PermissionGate';

export function RoleManagement() {
  return (
    <PermissionGate clientPermission="VIEW_ROLE_PAGE">
      <div>
        <h1>Role Management</h1>
        <PermissionGate clientPermission="EDIT_ROLE">
          <button>Create New Role</button>
        </PermissionGate>
        {/* List of roles */}
        <PermissionGate clientPermission="DELETE_ROLE">
          <button>Delete Role</button>
        </PermissionGate>
      </div>
    </PermissionGate>
  );
}
```
- Because permission is the info that cannot edited on the UI, consider create a seeder to insert it into the database
``` typescript
// permissions.seeder.ts
import { Seeder, Factory } from 'typeorm-seeding';
import { Connection } from 'typeorm';
import { Permission } from '../entities/permission.entity';
import { PERMISSIONS } from '../../shared/permissions';

export class CreatePermissions implements Seeder {
  public async run(factory: Factory, connection: Connection): Promise<void> {
    const permissionRepository = connection.getRepository(Permission);

    for (const [key, value] of Object.entries(PERMISSIONS)) {
      const existingPermission = await permissionRepository.findOne({ where: { key } });

      if (!existingPermission) {
        await permissionRepository.save({
          key,
          name: value.name,
          description: value.description,
          clientPermissions: value.clientPermissions,
          serverEndpoints: value.serverEndpoints,
        });
      } else {
        // Update existing permission if needed
        await permissionRepository.update(existingPermission.id, {
          name: value.name,
          description: value.description,
          clientPermissions: value.clientPermissions,
          serverEndpoints: value.serverEndpoints,
        });
      }
    }
  }
}
```
