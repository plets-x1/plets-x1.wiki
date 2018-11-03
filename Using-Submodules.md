The PLeTs project makes use of submodules to control access permissions to the SPL components. Unfortunately, git submodules are a very complicated and error-prone technology, and if used improperly, it can cause severe issues to the entire project structure. The following rules define how to safely use submodules and avoid future complications.

Breaking ANY of these rules will more than likely immediately cause problems in SEVERAL repositories. If this happens, LET EVERYONE KNOW IT HAPPENED. Other team members will have to be made aware of the problem and all affected repositories will be on lockdown until an administrator can fix the issue. DO NOT TRY TO FIX THE ISSUE YOURSELF UNLESS EXPLICITLY GIVEN PERMISSION BY AN ADMINISTRATOR. We would much rather stop what we're doing and fix it ourselves than have an even bigger mess to solve later on. Also don't be afraid to let us know: mistakes happen, and sometimes the wrong commands get used at the wrong times. Just make sure to always bear Rule 0 in mind, and everything should be okay.

Using submodules can become a nuisance due to git constantly asking you for credentials. To solve that problem, read [this](https://stackoverflow.com/questions/35942754/how-to-save-username-and-password-in-git) StackOverflow page. Use these tricks responsibly.

If you have any suggestions on how to improve our use of submodules, please let an administrator know and we will consider it. We are aware that the current usage rules are very clunky, but unfortunately we have not come up with better solutions yet.

0. NEVER modify a submodule. The purpose of submodules is to give one repository access to the artifacts contained in another, NOT to allow modification of an entire tree structure at once. If you wish to modify the contents of a submodule, clone that particular repository on its own and modify it there.

1. To access a repository, you must have permission to access all of its submodules. If you do not have that permission, errors may occur. Please let an administrator know and we will reassess the permissions.

2. Whenever working with a repository that contains submodules, remember to PULL all of those submodules before starting a work session. The modifications are NOT automatically propagated, so get in the habit of doing a recursive pull every time you start working on something. The command is:

```
git pull --recurse-submodules
```

3. Conversely, when working with a repository that contains submodules, do NOT use recursive push. This will most likely cause errors for anyone else working on those repositories, and may even over-write entire repositories with old information, requiring rollbacks. In general, you do not want to use ANY commands that begin with:

```
git submodule foreach --recursive
```

4. When creating a repository that must make use of submodules, make sure to add them responsibly. Remember you can only add repositories you have access permissions for. To add them properly, first make sure the repository you want to submodule is up to date on Github. Then, use the following command to add the submodule, and immediately push the main repository to update Github:

```
git submodule add -b [BranchName] [RepositoryURL]
git add --all
git commit -a -m "[Commit message]"
git push
```

5. When cloning a repository that contains submodules, you can make your life easier through the command:

```
git clone --recursive [URL]
```

Remember again that changes to submodules are NOT automatically propagated, so make sure to do a recursive pull after cloning, just to be sure:

```
git pull --recurse-submodules
```