# BASH-SCRIPTING-USER-MANAGEMENT-LINUX-
#  Linux Bash Scripting Challenge Lab
> **Platform:** Cisco Networking Academy / NDG Linux Essentials  
> **Topic:** Bash Scripting, User & Group Management, Permissions Automation  

---
## 📋 Table of Contents

1. [Overview](#overview)
2. [Case Scenario](#case-scenario)
3. [Lab Objectives](#lab-objectives)
4. [Prerequisites](#prerequisites)
5. [Script Design & Logic](#script-design--logic)
   - [Flow Overview](#flow-overview)
   - [Key Concepts Used](#key-concepts-used)
6. [The Script](#the-script)
7. [Making the Script Executable](#making-the-script-executable)
8. [Lab Walkthrough](#lab-walkthrough)
   - [Test 1 – Successful Execution](#test-1--successful-execution)
   - [Test 2 – Duplicate Group Error](#test-2--duplicate-group-error)
   - [Test 3 – Duplicate User Error](#test-3--duplicate-user-error)
9. [Verification & Deliverables](#verification--deliverables)
10. [Summary of Commands & Concepts Used](#summary-of-commands--concepts-used)
11. [Key Concepts](#key-concepts)

---

## Overview

This lab builds directly on the [User Management Challenge Lab](https://github.com/SOIGWA/USER-MANAGEMENT-LINUX-LAB). Rather than running user and group management commands one at a time — which is tedious and error-prone — this lab automates the entire process using a **Bash shell script**.

The script is designed to be **fully dynamic**: it accepts any username and group name as input, validates for duplicates, and provisions the user, group, directory, and permissions in a single execution.

---

## Case Scenario

In the previous User Management lab, each user, group, directory, and permission was configured manually from the command line. For a sysadmin managing many users or repeating the process across multiple servers, this approach is inefficient and risky.

Your task is to write a **Bash script** that:
- Prompts for a group name and validates it does not already exist
- Prompts for a username and validates it does not already exist
- Creates the user, group, password, home directory, and sets all required permissions automatically

---

## Lab Objectives

- [x] Accept any group name as input — no hardcoded values
- [x] Check for duplicate group names; report error and re-prompt if found
- [x] Accept any username as input — no hardcoded values
- [x] Check for duplicate usernames; report error and re-prompt if found
- [x] Create the user with a Bash login shell assigned to the new group
- [x] Set a password for the new user
- [x] Verify the user is a member of the new group
- [x] Create a directory at `/` with the same name as the user
- [x] Set directory ownership to the new user and group
- [x] Set directory permissions: full control for owner and group, sticky bit enabled
- [x] Make the script executable

---

## Prerequisites

- A Linux system with Bash (CentOS/RHEL/Ubuntu or equivalent)
- Root or `sudo` privileges
- A text editor (`nano`, `vim`, or `gedit`)
- Basic familiarity with the Linux terminal

---

## Script Design & Logic

### Flow Overview

The script follows this logical sequence:

```
START
  │
  ├──► Prompt for group name
  │       └── Check if group exists in /etc/group
  │               ├── EXISTS   → Print error → Re-prompt
  │               └── NOT FOUND → Create group → Continue
  │
  ├──► Prompt for username
  │       └── Check if user exists in /etc/passwd
  │               ├── EXISTS   → Print error → Re-prompt
  │               └── NOT FOUND → Create user (bash shell + new group) → Continue
  │
  ├──► Set password for new user
  │
  ├──► Verify user is a member of the group
  │
  ├──► Create directory at / with the username
  │
  ├──► Set ownership: user:group
  │
  └──► Set permissions: rwxrwx--- + sticky bit (1770)

END
```

### Key Concepts Used

| Concept | Usage in Script |
|---------|----------------|
| `read` | Captures user input interactively |
| `grep` | Searches `/etc/group` and `/etc/passwd` for existing entries |
| `$?` | Exit status of the last command — `0` = success, non-zero = failure |
| `while` loop | Re-prompts until a valid (non-duplicate) name is entered |
| `useradd` | Creates user with shell and primary group flags |
| `passwd` | Sets the user's password |
| `mkdir` | Creates the directory at `/` |
| `chown` | Sets ownership of the directory |
| `chmod 1770` | Sets full owner/group access + sticky bit |
| `id` | Verifies group membership of the new user |

---

## The Script

Create the script file:

```bash
sudo nano /usr/local/bin/user_setup.sh
```

Paste the following content:

```bash
#!/bin/bash

echo "========================================"
echo "   Linux User Provisioning Script"
echo "========================================"
echo ""

# -------------------------------------------------------
# STEP 1: Prompt for a unique group name
# -------------------------------------------------------
while true; do
    read -p "Enter the name for the new group: " GROUP_NAME

    # Check if the group already exists
    grep -q "^${GROUP_NAME}:" /etc/group
    if [ $? -eq 0 ]; then
        echo "[ERROR] Group '${GROUP_NAME}' already exists. Please choose a different name."
        echo ""
    else
        # Group does not exist — create it
        groupadd "${GROUP_NAME}"
        if [ $? -eq 0 ]; then
            echo "[SUCCESS] Group '${GROUP_NAME}' has been created."
            echo ""
            break
        else
            echo "[ERROR] Failed to create group '${GROUP_NAME}'. Try again."
            echo ""
        fi
    fi
done

# -------------------------------------------------------
# STEP 2: Prompt for a unique username
# -------------------------------------------------------
while true; do
    read -p "Enter the name for the new user: " USER_NAME

    # Check if the user already exists
    grep -q "^${USER_NAME}:" /etc/passwd
    if [ $? -eq 0 ]; then
        echo "[ERROR] User '${USER_NAME}' already exists. Please choose a different name."
        echo ""
    else
        # User does not exist — create with bash shell and primary group
        useradd -m -s /bin/bash -g "${GROUP_NAME}" "${USER_NAME}"
        if [ $? -eq 0 ]; then
            echo "[SUCCESS] User '${USER_NAME}' has been created with Bash shell."
            echo "          Primary group set to: '${GROUP_NAME}'"
            echo ""
            break
        else
            echo "[ERROR] Failed to create user '${USER_NAME}'. Try again."
            echo ""
        fi
    fi
done

# -------------------------------------------------------
# STEP 3: Set password for the new user
# -------------------------------------------------------
echo "Set a password for '${USER_NAME}':"
passwd "${USER_NAME}"
echo ""

# -------------------------------------------------------
# STEP 4: Verify group membership
# -------------------------------------------------------
echo "--- Group Membership Verification ---"
id "${USER_NAME}"
echo ""

# -------------------------------------------------------
# STEP 5: Create directory at / with the username
# -------------------------------------------------------
mkdir "/${USER_NAME}"
if [ $? -eq 0 ]; then
    echo "[SUCCESS] Directory '/${USER_NAME}' has been created."
else
    echo "[ERROR] Failed to create directory '/${USER_NAME}'."
    exit 1
fi

# -------------------------------------------------------
# STEP 6: Set ownership of the directory
# -------------------------------------------------------
chown "${USER_NAME}:${GROUP_NAME}" "/${USER_NAME}"
echo "[SUCCESS] Ownership of '/${USER_NAME}' set to '${USER_NAME}:${GROUP_NAME}'."

# -------------------------------------------------------
# STEP 7: Set permissions (rwxrwx--- + sticky bit)
# -------------------------------------------------------
chmod 1770 "/${USER_NAME}"
echo "[SUCCESS] Permissions on '/${USER_NAME}' set to 1770 (rwxrwx--T)."
echo ""

# -------------------------------------------------------
# STEP 8: Final summary
# -------------------------------------------------------
echo "========================================"
echo "   Provisioning Complete — Summary"
echo "========================================"
echo "  User      : ${USER_NAME}"
echo "  Group     : ${GROUP_NAME}"
echo "  Shell     : /bin/bash"
echo "  Directory : /${USER_NAME}"
echo ""
echo "  Directory Details:"
ls -ld "/${USER_NAME}"
echo ""
echo "  User Info:"
id "${USER_NAME}"
echo "========================================"
```
<img width="769" height="604" alt="Screenshot 2026-06-03 121901" src="https://github.com/user-attachments/assets/82ef8e47-3b0e-4c3a-9cd2-9e355faba43e" /> <img width="783" height="591" alt="Screenshot 2026-06-03 122147" src="https://github.com/user-attachments/assets/e9ee95d3-75f5-4779-a367-47bb98cb2a93" />
<img width="739" height="605" alt="Screenshot 2026-06-03 122217" src="https://github.com/user-attachments/assets/679c10cd-e522-4675-ae28-5b9be984fd5f" />


## Making the Script Executable

After saving the script, grant it execute permissions:

```bash
sudo chmod +x /user_setup.sh
```

Verify the permission change:

```bash
ls -l user_setup.sh
```

Expected output:
```
-rwxr-xr-x 1 root root 2048 Jan 01 00:00 user_setup.sh
```
<img width="446" height="168" alt="Screenshot 2026-06-03 122455" src="https://github.com/user-attachments/assets/81431ec7-a31f-4a4e-a9f7-6b1f84b032ca" />

## Lab Walkthrough

---

### Test 1 – Successful Execution

Run the script with a **new, unique group and username**:

```bash
sudo user_setup.sh
```

Sample interaction:

```
========================================
   Linux User Provisioning Script
========================================

Enter the name for the new group: devteam
[SUCCESS] Group 'devteam' has been created.

Enter the name for the new user: jsmith
[SUCCESS] User 'jsmith' has been created with Bash shell.
          Primary group set to: 'devteam'

Set a password for 'jsmith':
New password:
Retype new password:
passwd: password updated successfully

--- Group Membership Verification ---
uid=1001(jsmith) gid=1001(devteam) groups=1001(devteam)

[SUCCESS] Directory '/jsmith' has been created.
[SUCCESS] Ownership of '/jsmith' set to 'jsmith:devteam'.
[SUCCESS] Permissions on '/jsmith' set to 1770 (rwxrwx--T).

========================================
   Provisioning Complete — Summary
========================================
  User      : jsmith
  Group     : devteam
  Shell     : /bin/bash
  Directory : /jsmith

  Directory Details:
drwxrwx--T 2 jsmith devteam 6 Jan 01 00:00 /jsmith

  User Info:
uid=1001(jsmith) gid=1001(devteam) groups=1001(devteam)
========================================
```
<img width="632" height="484" alt="image" src="https://github.com/user-attachments/assets/06944893-4cb2-48e8-9f17-41f0340c1536" />
<img width="607" height="580" alt="image" src="https://github.com/user-attachments/assets/df6959c7-aa7a-4e08-a6e6-b94a7feb8272" />

### Test 2 – Duplicate Group Error

Run the script again using a **group name that already exists** (e.g., `devteam` from the previous run):

```bash
sudo /usr/local/bin/user_setup.sh
```

Sample interaction:

```
========================================
   Linux User Provisioning Script
========================================

Enter the name for the new group: devteam
[ERROR] Group 'devteam' already exists. Please choose a different name.

Enter the name for the new group: marketing
[SUCCESS] Group 'marketing' has been created.
...
```
<img width="741" height="262" alt="image" src="https://github.com/user-attachments/assets/bd587db5-6a1a-426a-bc23-85a895ca4a12" />

### Test 3 – Duplicate User Error

Run the script and attempt to create a **username that already exists** (e.g., `jsmith`):

```bash
sudo /usr/local/bin/user_setup.sh
```

Sample interaction:

```
========================================
   Linux User Provisioning Script
========================================

Enter the name for the new group: supportteam
[SUCCESS] Group 'supportteam' has been created.

Enter the name for the new user: jsmith
[ERROR] User 'jsmith' already exists. Please choose a different name.

Enter the name for the new user: adoe
[SUCCESS] User 'adoe' has been created with Bash shell.
          Primary group set to: 'supportteam'
...
```
<img width="565" height="141" alt="image" src="https://github.com/user-attachments/assets/4c7f7b17-1aec-4ff0-afa6-07d7dccb44dc" />

## Verification & Deliverables

After running the script, use these commands to confirm everything was provisioned correctly:

```bash
# Verify the group was created
grep "devteam" /etc/group

# Verify the user was created
grep "jsmith" /etc/passwd

# Verify group membership
id jsmith

# Verify directory was created with correct permissions and ownership
ls -ld /jsmith
```

### Full Verification Block

```bash
echo "=== Group Entry ==="
grep "${GROUP_NAME}" /etc/group

echo "=== Passwd Entry ==="
grep "${USER_NAME}" /etc/passwd

echo "=== User ID & Group Membership ==="
id "${USER_NAME}"

echo "=== Directory Permissions ==="
ls -ld "/${USER_NAME}"
```

<img width="492" height="161" alt="image" src="https://github.com/user-attachments/assets/71baa10f-084b-4312-b81e-21f9858c7fc7" />

## Summary of Commands & Concepts Used

| Command / Concept | Purpose |
|-------------------|---------|
| `#!/bin/bash` | Shebang — declares this file as a Bash script |
| `read -p` | Prompts the user for input and stores it in a variable |
| `grep -q "^name:" /etc/group` | Silently checks if a group exists in the group file |
| `grep -q "^name:" /etc/passwd` | Silently checks if a user exists in the passwd file |
| `$?` | Exit status of the last command (`0` = success) |
| `while true` / `break` | Loop that re-prompts until valid input is received |
| `groupadd` | Creates a new group |
| `useradd -m -s /bin/bash -g` | Creates user with home dir, Bash shell, and primary group |
| `passwd` | Interactively sets the user's password |
| `id` | Displays UID, GID, and group memberships |
| `mkdir` | Creates a new directory |
| `chown user:group` | Sets ownership of file or directory |
| `chmod 1770` | Sets `rwxrwx---` + sticky bit on a directory |
| `ls -ld` | Lists directory details including permissions |
| `chmod +x` | Makes the script executable |

---

## Key Concepts

### Exit Status (`$?`)

Every command in Linux returns an exit code when it finishes:

```bash
grep -q "^mygroup:" /etc/group
echo $?   # 0 = found (group exists), 1 = not found
```

This is the core mechanism the script uses to detect duplicates and validate command success.

### `grep -q` with Anchored Pattern

```bash
grep -q "^${GROUP_NAME}:" /etc/group
```

- `^` — anchors the match to the **start of the line**, preventing partial matches (e.g., `dev` matching `devteam`)
- `:` — matches the colon delimiter immediately after the name in `/etc/group` and `/etc/passwd`
- `-q` — **quiet mode**: suppresses output; we only care about the exit code

### `while true` / `break` Loop

```bash
while true; do
    read -p "Enter group name: " GROUP_NAME
    grep -q "^${GROUP_NAME}:" /etc/group
    if [ $? -eq 0 ]; then
        echo "[ERROR] Already exists."
    else
        groupadd "$GROUP_NAME"
        break   # Exit the loop on success
    fi
done
```

The loop runs indefinitely until a valid, unique name is provided and the `break` statement is reached.

### Sticky Bit (`1770`)

Setting `chmod 1770` gives:
- **Owner:** `rwx` — full access
- **Group:** `rwx` — full access  
- **Others:** `---` — no access
- **Sticky bit (`T`):** Only the file's owner can delete it, even if others have write access

```bash
chmod 1770 /jsmith
# Results in: drwxrwx--T
```

### Permission Octal Reference

```
Permission  Binary  Octal
  rwx        111      7
  rw-        110      6
  r-x        101      5
  r--        100      4
  ---        000      0

Sticky bit prefix = 1 → chmod 1770
```

---

## 📚 Curriculum References

- **Module 11** – Basic Scripting  
- **Module 16** – Creating Users and Groups  
- **Module 17** – Ownership and Permissions  

---

*Lab completed as part of the NDG Linux Essentials course on Cisco Networking Academy.*
