# Reader – Cylab Academy CTF Writeup

## 1. Challenge Information

- **Challenge Name:** Reader
- **Platform:** Cylab Academy
- **Category:** Linux File Permissions
- **Difficulty:** Beginner

## 2. Challenge Description

The challenge was provided by Cylab Academy with the description: *"You can see the flag, but can you open it?"*

The `flag.txt` file was visible, but its permissions were set to `----------`, preventing me from reading its contents.

**Objective:** Identify why the file could not be read and modify its Linux permissions to access the flag.

## 3. Initial Enumeration

First, I connected to the challenge machine using SSH.

```bash
ssh -p 33452 ctf-player@chatelaine.cylabacademy.net
```

After connecting, I checked the files in my current directory.

```bash
ls
```

**Observation:** I found a file named `flag.txt`.

Next, I tried to read the file.

```bash
cat flag.txt
```

**Output:**

```text
cat: flag.txt: Permission denied
```

This indicated that I did not have permission to read the file.

## 4. Identifying the Problem

To investigate the issue, I listed all files with their detailed permissions.

```bash
ls -la
```

**Output:**

```text
total 8
drwxr-xr-x 1 ctf-player ctf-player  20 Dec 31 07:20 .
drwxr-xr-x 1 root       root        24 Nov 23 21:28 ..
drwx------ 2 ctf-player ctf-player  34 Dec 31 07:20 .cache
-rw-r--r-- 1 ctf-player ctf-player 137 Nov 23 21:17 .profile
---------- 1 ctf-player ctf-player  43 Nov 23 21:28 flag.txt
```

**Observation:**

I noticed that the permissions of `flag.txt` were:

```text
----------
```

This meant that no read, write, or execute permissions were assigned to the owner, group, or others.

However, the file was owned by the current user, `ctf-player`.

## 5. Solution

Since I was the owner of the file, I could change its permissions using the `chmod` command.

I executed:

```bash
chmod 644 flag.txt
```

This modified the file permissions.

The permission `644` means:

- **Owner (6):** Read and Write
- **Group (4):** Read
- **Others (4):** Read

After changing the permissions, I tried reading the file again.

```bash
cat flag.txt
```

This time, the file contents were displayed successfully.

## 6. Captured Flag

```text
academy{1_0wn_17_s0_1_c4n_r34d_17_34070f59}
```

## 7. Learning Outcomes

Through this challenge, I learned:

1. How to check file permissions using `ls -la`.
2. How Linux file permissions work.
3. The difference between file ownership and file permissions.
4. How to modify file permissions using `chmod`.
5. How to resolve a permission-denied error.

## 8. Conclusion

The Reader challenge helped me understand Linux file permissions and how they control access to files.

I learned that even if a file is visible in a directory, its contents cannot be accessed without the required permissions. By using `chmod`, I was able to modify the permissions and successfully retrieve the flag.


<img width="1218" height="440" alt="Reader challenge" src="https://github.com/user-attachments/assets/19b1243e-e5f0-40e4-b531-84dc28e0d80f" />

