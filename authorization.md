### TODO
## Phrase I: Simple authentication
   Authentication supported by logging in the Kimchi with user and user password from the client.  And the client is authenticated with the user.

## Phrase II: Role based authorization
    Two role will be defined.  One is the administrator role and the other is the normal user.  The administrator can do everything including VM lifecycle management, network and storage lifecycle management.  The normal user can only view, start and stop the VM assigned to him

## Phrase III: More refined operations can be customized and granted to the roles 
     We can define the operations into various groups. And one role can be granted one or more operations' permissions.