# Practical 2: Linux File Permissions, Process Management and User Information

## 📌 Aim
To perform file and directory administration, inspect and modify file permissions, monitor processes, and examine user information in Linux.

## 🏫 Institute Details
- **Institute:** S. B. Jain Institute of Technology, Management & Research, Nagpur
- **Subject:** Linux/Unix Shell Scripting Lab
- **Subject Code:** N-SECIT401P
- **Academic Session:** 2026–27
- **Practical No.:** 02

## 🛠️ Software / Tools Required
- Ubuntu Linux
- Bash Terminal
- Killercoda Online Linux Terminal / Ubuntu Virtual Machine

## 📖 Concepts Covered
1. Linux file and directory administration.
2. Understanding file permissions (Read, Write, Execute).
3. Changing permissions using `chmod`.
4. Identifying current user and group information.
5. Monitoring running processes using `ps` and `top`.
6. Creating and terminating background processes.
7. Understanding Process IDs (PID).

## 💻 Commands Executed

### Step 1: Create a Practice Directory and File
```bash
mkdir -p ~/NSECIT401P/Practical02
cd ~/NSECIT401P/Practical02
echo "Permission practice file" > sample.txt
```

### Step 2: Inspect File Permissions
```bash
ls -l sample.txt
```

### Step 3: Change Permissions Using Symbolic Mode
```bash
chmod u+x sample.txt
ls -l sample.txt
```

### Step 4: Change Permissions Using Numeric Mode
```bash
chmod 640 sample.txt
ls -l sample.txt
```

**Permission Explanation:**

| Number | Permission |
|---|---|
| 6 | Owner: Read + Write |
| 4 | Group: Read |
| 0 | Others: No Permission |

Expected permission:
```text
-rw-r-----
```

### Step 5: Display User and Group Information
```bash
whoami
id
groups
```

### Step 6: View Running Processes
```bash
ps
ps -ef | head
top
```

### Step 7: Start a Background Process
```bash
sleep 300 &
PID=$!
echo "Started practice process with PID: $PID"
```

### Step 8: Identify the Process
```bash
ps -p "$PID"
```

### Step 9: Stop the Background Process
```bash
kill "$PID"
ps -p "$PID"
```

The process is terminated using its stored Process ID (PID).

## 📊 Expected Output / Observations

- Successfully created the `Practical02` directory and `sample.txt` file.
- Inspected file permissions using `ls -l`.
- Modified file permissions using symbolic and numeric `chmod` commands.
- Observed `-rw-r-----` after executing `chmod 640 sample.txt`.
- Identified the current username using `whoami`.
- Displayed user ID and group information using `id` and `groups`.
- Monitored running processes using `ps` and `top`.
- Created a background process using `sleep 300 &`.
- Identified the process using its PID.
- Successfully terminated the practice process using `kill`.

## 🎯 Learning Outcomes

After completing this practical, I learned:

1. How to create and manage files and directories in Linux.
2. How to inspect Linux file permissions.
3. How to modify permissions using symbolic and numeric modes.
4. How to identify the current user and group information.
5. How to monitor running processes in Linux.
6. How to create and terminate background processes using PID.

## 📝 Conclusion

Successfully performed Linux file and directory administration, inspected and modified file permissions using `chmod`, examined user and group information, monitored running processes using `ps` and `top`, and created and terminated a background process using its Process ID (PID).

---

**Practical 2 Completed Successfully!** ✅

**Subject:** Linux/Unix Shell Scripting Lab  
**Academic Session:** 2026–27
