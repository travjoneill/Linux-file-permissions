# File Permissions in Linux

## Project Description
As a security professional working with a research team at a large organization, my responsibility is to ensure users on the team are authorized with the appropriate permissions to keep the system secure.

In this project, I examined existing permissions on the file system to determine whether they matched the required authorization levels. Where permissions were overly permissive, I modified them to authorize the appropriate users and remove unauthorized access.

---

## Step 1: Check File and Directory Details
Below are the contents of the `/home/researcher2/projects` directory. The `ls -l` command is used to display all contents along with details regarding permissions, ownership, file size, and modification dates.

```bash
ls -l /home/researcher2/projects
```

![Directory contents and permissions output](images/File Permissions 1.png)

---

## Step 2: Describe the Permissions String
The permissions string in the first column provides key details about each file and directory:

* **1st character (File Type):** A `d` indicates a directory, while a `-` indicates a regular file.
* **2nd–4th characters (User/Owner):** Permissions set for the file or directory owner. For the directory shown, the user has `rwx` (Read, Write, and Execute) permissions over the entire directory.
* **5th–7th characters (Group):** Permissions set for the assigned group. In this case, the group has execute-only access.
* **8th–10th characters (Others):** Permissions for anyone else outside of the owner or group. While no outside users have access to the directory itself, several files listed under the `drafts` directory allow access to other users.

---

## Step 3: Change File Permissions
Next, I needed to update permissions on any file or directory where **Other** users (characters 8–10) had Write (`w`) permissions. 

The only instance where this occurred was on the `project_k.txt` file. I ran the following command to remove write permissions for other users and bring the directory into compliance:

```bash
chmod o-w project_k.txt
```

As shown in the updated output below (checking the 9th character in the first column), none of the files or directories now grant Write permissions to other users.

![Updated permissions confirming write access removed for others](images/02.png)
