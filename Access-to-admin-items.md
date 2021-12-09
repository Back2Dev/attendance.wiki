If you can't get to the admin menu, and you don't have a "Switch roles" item under your profile menu, you can add the ADM role to yourself using the following steps:

Assuming you have the app running. Use your mongo client to find out the userId for the user you are logged in as, eg jCPns8sBA66EvK7DK

```
cd attendance/b2b-app
meteor shell


Welcome to the server-side interactive shell!

Tab completion is enabled for global variables.

Type .reload to restart the server and the shell.
Type .exit to disconnect from the server and leave the shell.
Type .help for additional help.

>
```

Replace `userId` with your userId from the database (something like `jCPns8sBA66EvK7DK`:

```
> Package['alanning:roles'].Roles.addUsersToRoles('userId', ['ADM','COA','MEM'])
```

And you should now have access.

## Alternative approach

The problem may have happened because you originally created the database (implicitly) before the upgrade to the roles package went in.

Another (simpler) solution is to reset your database with this command:

```
meteor reset
```
