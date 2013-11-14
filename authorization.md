## Phrase I: Simple authentication (Done)
   Authentication supported by logging in the Kimchi with user and user password from the client.  And the client is authenticated with the user.

## Phrase II: Role based authorization
    Two role will be defined.  One is the administrator role and the other is the normal user.  The administrator can do everything including VM lifecycle management, network and storage lifecycle management.  The normal user can only view, start and stop the VM assigned to him

## Phrase III: More refined operations can be granted to the roles by the administrator.  
    All of the operations can be defined into various groups. And one role can be granted one or more permissions with operation groups