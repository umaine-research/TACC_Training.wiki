Folder/File Permissions
===============

Files within your main directories (```$HOME```, ```$WORK2```, ```$SCRATCH```) should be private and not viewable to others unless modified by you, the user. There are three different permission actions that can be set with a file and three different types of users: 


| Action        | User                |
| ------------- |:------------------- |
| Read ( r )    | Owner ( u )         |
| Write ( w )   | Group member ( g )  |
| Execute ( x ) | Everyone else ( o ) |



> NOTE: Each type of user can have one, or all of the permissions listed. Be sure to consider both the file permissions and the directory permissions.

 
<br />

If you want to make a file writable, you need to know who should be allowed to write the file. If you want ‘anyone or everyone’, then you can simply assign the ‘ x ‘ permission to all three types of users using the ```chmod``` command, which is the standard command for making changes to permissions of files. First you specify which users you want to modify, then use the plus (+) or minus (-) to add or take away permissions. 

1. For example, if you want a file to be only executable by you, the user, input the command as follows: ```chmod u+x testfile.sh```

2. Similarly, if you want the file to be executable by everyone, you would instead use the following command to give executable permissions to all ‘a’ (owner, group, others): ```chmod a+x testfile.sh```

3. To modify the permissions of a folder and all files within it to allow all group members to read, write, and execute contents, use the following command: ```chmod -R g+rwX testfolder```

    In order to view the file permissions for everything within a particular directory, you can check the current permissions by running the following command: ```ls -ltr```  The prompt will return information regarding permissions, number of files contained within a directory, and group assigned to a given folder as follows:

<br />

![Permissions](https://i.imgur.com/EoP5yIQ.png)

<br />

The ten permission flags are given in the highlighted box above. The first flag is designated with a ‘d’ to indicate a directory or ‘ - ‘ to indicate a file. The remaining nine flags, in groups of three, indicate:

![](https://i.imgur.com/R57oKU2.png)

<br />

All combinations of permissions are as follows:



| Permission              | rwx |
| ----------------------- | --- |
| read, write and execute | rwx |
| read and write          | rw- |
| read and execute        | r-x |
| read only               | r-- |
| write and execute       | -wx |
| write only              | -w- |
| execute only            | --x |
| none                    | --- |

<br />

Additional things to note regarding directory permissions:

1. Users who have write permission for a directory can delete files in the directory, without having write permission for those files. 

2. Subdirectories can have less restrictive permissions than their parent directories. However, if you change directory permissions recursively ($-R), you are changing the permissions for all files and subdirectories in that directory tree.

3. You can give a user read permission for a file, but the user won’t have access to it without also having permission to traverse the directory tree that contains the file.

<br />
