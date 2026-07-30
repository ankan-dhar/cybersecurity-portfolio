# File Permissions in Linux

## Project Description

The research team at my organization needed the file permissions within the `projects` directory reviewed and corrected. Some files and directories had broader access than they should, which created unnecessary security risk. My task was to check the existing permissions, compare them against what the organization required, and use Linux commands to correct any mismatches.

## Check File and Directory Details

I began by listing the contents of the `projects` directory to see the current permissions on each file and folder:

```bash
researcher2@c87aed144464:~/projects$ ls -la
total 32
drwxr-xr-x 3 researcher2 research_team 4096 Jul 30 06:12 .
drwxr-xr-x 3 researcher2 research_team 4096 Jul 30 06:31 ..
-rw--w---- 1 researcher2 research_team   46 Jul 30 06:12 .project_x.txt
drwx--x--- 2 researcher2 research_team 4096 Jul 30 06:12 drafts
-rw-rw-rw- 1 researcher2 research_team   46 Jul 30 06:12 project_k.txt
-rw-r----- 1 researcher2 research_team   46 Jul 30 06:12 project_m.txt
-rw-rw-r-- 1 researcher2 research_team   46 Jul 30 06:12 project_r.txt
-rw-rw-r-- 1 researcher2 research_team   46 Jul 30 06:12 project_t.txt
```

The `-la` flags gave me a detailed, long-format listing that also revealed hidden files. From this output, I identified one hidden file (`.project_x.txt`), one directory (`drafts`), and several regular project files. Each line's leading 10-character string shows the exact permissions set for that file or directory, which I used as my baseline before making any changes.

## Describe the Permissions String

The 10-character permission string is broken into four parts:

- **1st character:** File type — `d` for directory, `-` for a regular file.
- **2nd-4th characters:** Read, write, and execute permissions for the **user** (owner).
- **5th-7th characters:** Read, write, and execute permissions for the **group**.
- **8th-10th characters:** Read, write, and execute permissions for **other** (everyone else on the system).

A `-` in any position means that specific permission is not granted.

For example, `project_t.txt` had the permission string `-rw-rw-r--`. The leading `-` shows it's a regular file, not a directory. Positions 2 and 5 are both `r`, and position 8 is also `r`, meaning the user, group, and other can all read the file. Positions 3 and 6 are `w`, so both the user and group can write to it, but position 9 is `-`, meaning other cannot. No `x` appears anywhere in the string, so no one has execute permissions on this file.

## Change File Permissions

The organization required that no one outside the user and group (i.e., "other") should have write access to any file. Reviewing my earlier output, I found that `project_k.txt` had `-rw-rw-rw-`, meaning other still had write access. I corrected this with:

```bash
researcher2@c87aed144464:~/projects$ chmod o-w project_k.txt
researcher2@c87aed144464:~/projects$ ls -la
total 32
drwxr-xr-x 3 researcher2 research_team 4096 Jul 30 06:12 .
drwxr-xr-x 3 researcher2 research_team 4096 Jul 30 06:31 ..
-rw--w---- 1 researcher2 research_team   46 Jul 30 06:12 .project_x.txt
drwx--x--- 2 researcher2 research_team 4096 Jul 30 06:12 drafts
-rw-rw-r-- 1 researcher2 research_team   46 Jul 30 06:12 project_k.txt
-rw-r----- 1 researcher2 research_team   46 Jul 30 06:12 project_m.txt
-rw-rw-r-- 1 researcher2 research_team   46 Jul 30 06:12 project_r.txt
-rw-rw-r-- 1 researcher2 research_team   46 Jul 30 06:12 project_t.txt
```

The `chmod` command modifies permissions, and `o-w` specifically removes write access from other while leaving user and group permissions untouched. After running it, `project_k.txt` changed from `-rw-rw-rw-` to `-rw-rw-r--`, confirming that other no longer had write access.

## Change File Permissions on a Hidden File

The hidden file `.project_x.txt` had recently been archived, and the organization wanted only the user and group to retain read access, with no write access for anyone. Its original permissions were `-rw--w----`, meaning the user had read/write, and the group had write-only, with no read access — not what was needed. I corrected this with:

```bash
researcher2@c87aed144464:~/projects$ chmod u=r,g=r .project_x.txt
researcher2@c87aed144464:~/projects$ ls -la
total 32
drwxr-xr-x 3 researcher2 research_team 4096 Jul 30 06:12 .
drwxr-xr-x 3 researcher2 research_team 4096 Jul 30 06:31 ..
-r--r----- 1 researcher2 research_team   46 Jul 30 06:12 .project_x.txt
drwx--x--- 2 researcher2 research_team 4096 Jul 30 06:12 drafts
-rw-rw-r-- 1 researcher2 research_team   46 Jul 30 06:12 project_k.txt
-rw------- 1 researcher2 research_team   46 Jul 30 06:12 project_m.txt
-rw-rw-r-- 1 researcher2 research_team   46 Jul 30 06:12 project_r.txt
-rw-rw-r-- 1 researcher2 research_team   46 Jul 30 06:12 project_t.txt
```

Rather than removing and adding individual permissions, I used `chmod u=r,g=r` to directly set the user's permissions to read-only and the group's permissions to read-only, in a single command. This resulted in `-r--r-----`, giving both the user and group read-only access, with no write access for anyone and no access at all for other — matching the archived status the organization wanted. I also confirmed `.project_x.txt` is a hidden file, since its name begins with a period (`.`).

## Change Directory Permissions

The organization wanted only the `researcher2` user to be able to access the `drafts` directory and its contents, meaning no one else should have execute permissions on it. The original permissions were `drwx--x---`, which showed the group still had execute access. I corrected this with:

```bash
researcher2@c87aed144464:~/projects$ chmod g-x drafts
researcher2@c87aed144464:~/projects$ ls -la
total 32
drwxr-xr-x 3 researcher2 research_team 4096 Jul 30 06:12 .
drwxr-xr-x 3 researcher2 research_team 4096 Jul 30 06:31 ..
-r--r----- 1 researcher2 research_team   46 Jul 30 06:12 .project_x.txt
drwx------ 2 researcher2 research_team 4096 Jul 30 06:12 drafts
-rw-rw-r-- 1 researcher2 research_team   46 Jul 30 06:12 project_k.txt
-rw------- 1 researcher2 research_team   46 Jul 30 06:12 project_m.txt
-rw-rw-r-- 1 researcher2 research_team   46 Jul 30 06:12 project_r.txt
-rw-rw-r-- 1 researcher2 research_team   46 Jul 30 06:12 project_t.txt
```

The `g-x` argument removes execute permission from the group specifically. After running the command, `drafts` changed from `drwx--x---` to `drwx------`, meaning only the `researcher2` user retains execute access, while group and other have none — restricting the directory exactly as required.

## Summary

I reviewed and corrected file and directory permissions within the `projects` directory to match my organization's authorization requirements. I began by using `ls -la` to check the existing permissions across all files, including hidden ones. Based on that review, I used the `chmod` command to remove write access from other on `project_k.txt`, restrict the hidden file `.project_x.txt` to read-only access for the user and group, and remove group execute access from the `drafts` directory. Each change was verified afterward with `ls -la` to confirm the permissions matched what the organization required.
