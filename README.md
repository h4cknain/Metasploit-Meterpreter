# Metasploit Meterpreter

![Cybersecurity](https://img.shields.io/badge/Focus-Cybersecurity-red)
![Metasploit](https://img.shields.io/badge/Tool-Metasploit-blue)
![Meterpreter](https://img.shields.io/badge/Payload-Meterpreter-orange)
![Learning](https://img.shields.io/badge/Type-Learning%20Notes-green)
![Platform](https://img.shields.io/badge/Platform-TryHackMe-black)

> Personal cybersecurity learning repository covering **Metasploit Meterpreter**, its architecture, payload types, commands, and post-exploitation concepts.

---

## Overview

**Meterpreter** is a Metasploit payload designed to support authorized penetration testing and post-exploitation activities.

It provides an interactive agent that allows security professionals to inspect and interact with a target system through specialized commands.

This repository documents the concepts and commands covered in the lecture.

---

## Table of Contents

* [Learning Objectives](#-learning-objectives)
* [What is Meterpreter](#-what-is-meterpreter)
* [How Meterpreter Works](#-how-meterpreter-works)
* [Meterpreter Payload Types](#-meterpreter-payload-types)
* [Listing Meterpreter Payloads](#-listing-meterpreter-payloads)
* [Meterpreter Commands](#-meterpreter-commands)
* [Post-Exploitation](#-post-exploitation)
* [Important Commands](#-important-commands)
* [Key Takeaways](#-key-takeaways)
* [Defensive Perspective](#-defensive-perspective)
* [Lab Safety](#-lab-safety)
* [Learning Resources](#-learning-resources)

---

# Learning Objectives

By completing this lecture, I learned:

* What Meterpreter is
* How Meterpreter operates
* Staged vs inline payloads
* Different Meterpreter payload variants
* Common Meterpreter commands
* Process enumeration and migration
* Privilege identification
* File searching
* Windows hash dumping
* Basic post-exploitation workflows
* Limitations of Meterpreter's stealth capabilities

---

# What is Meterpreter?

Meterpreter is a **Metasploit payload** that provides an interactive agent on a target system.

It is designed to assist authorized penetration testers with:

* System enumeration
* File-system interaction
* Process management
* Network inspection
* Post-exploitation activities
* Privilege-related operations

Meterpreter versions vary according to the target operating system, architecture, and payload configuration.

---

# How Meterpreter Works

Meterpreter is designed to operate primarily **in memory** rather than requiring a traditional executable file to remain on disk.

### Main characteristics

* Executes in memory
* Provides an interactive session
* Can communicate with the Metasploit host through an encrypted channel
* Can interact with existing processes
* Supports multiple extensions and command sets

### Important Security Note

Memory-based execution and encrypted communication can make detection more difficult for some security controls, but **Meterpreter is not undetectable**.

Modern:

* Antivirus
* EDR
* IDS
* IPS
* Network monitoring

can detect Meterpreter or its associated behavior.

---

# Meterpreter Payload Types

Metasploit payloads can generally be divided into two categories.

### Staged Payload

A staged payload delivers the payload in multiple steps.

```text
Initial Stager → Connection → Remaining Payload
```

**Advantage:** Smaller initial payload.

### Inline / Single Payload

The complete payload is delivered in a single step.

```text
Complete Payload → Target
```

Meterpreter is available in both staged and inline variants.

---

# Listing Meterpreter Payloads

Meterpreter payloads can be listed using:

```bash
msfvenom --list payloads | grep meterpreter
```

The available payloads depend on:

* Operating system
* CPU architecture
* Communication method
* Staged/inline configuration

---

# Meterpreter Commands

> Always run `help` first because available commands vary between Meterpreter versions.

## Core Commands

| Command      | Description                      |
| ------------ | -------------------------------- |
| `background` | Backgrounds the current session  |
| `exit`       | Terminates the session           |
| `guid`       | Gets session GUID                |
| `help`       | Displays available commands      |
| `info`       | Displays Post module information |
| `irb`        | Opens an interactive Ruby shell  |
| `load`       | Loads Meterpreter extensions     |
| `migrate`    | Migrates to another process      |
| `run`        | Executes a script/Post module    |
| `sessions`   | Switches between sessions        |

---

## File System Commands

| Command    | Description                 |
| ---------- | --------------------------- |
| `cd`       | Changes directory           |
| `ls`       | Lists files                 |
| `pwd`      | Displays current directory  |
| `edit`     | Edits a file                |
| `cat`      | Displays file contents      |
| `rm`       | Deletes a file              |
| `search`   | Searches for files          |
| `upload`   | Uploads files/directories   |
| `download` | Downloads files/directories |

---

## Networking Commands

| Command    | Description                  |
| ---------- | ---------------------------- |
| `arp`      | Displays ARP cache           |
| `ifconfig` | Displays network interfaces  |
| `netstat`  | Displays network connections |
| `portfwd`  | Forwards ports               |
| `route`    | Views/modifies routing table |

---

## System Commands

| Command    | Description                  |
| ---------- | ---------------------------- |
| `clearev`  | Clears event logs            |
| `execute`  | Executes a command           |
| `getpid`   | Displays current PID         |
| `getuid`   | Displays current user        |
| `kill`     | Terminates a process         |
| `pkill`    | Terminates processes by name |
| `ps`       | Lists running processes      |
| `reboot`   | Reboots the system           |
| `shell`    | Opens system command shell   |
| `shutdown` | Shuts down the system        |
| `sysinfo`  | Displays system information  |

---

## Other Commands

| Command         | Description                                |
| --------------- | ------------------------------------------ |
| `idletime`      | Shows remote user idle time                |
| `keyscan_dump`  | Dumps captured keystrokes                  |
| `keyscan_start` | Starts keystroke capture                   |
| `keyscan_stop`  | Stops keystroke capture                    |
| `screenshare`   | Watches remote desktop                     |
| `screenshot`    | Captures screenshot                        |
| `record_mic`    | Records microphone audio                   |
| `webcam_chat`   | Starts webcam chat                         |
| `webcam_list`   | Lists webcams                              |
| `webcam_snap`   | Captures webcam image                      |
| `webcam_stream` | Streams webcam                             |
| `getsystem`     | Attempts SYSTEM-level privilege escalation |
| `hashdump`      | Dumps Windows SAM hashes                   |

> Availability depends on the Meterpreter version, target OS, privileges, and hardware.

---

# Post-Exploitation

## `getuid`

Determines the account under which Meterpreter is running.

```text
meterpreter > getuid
```

Useful for identifying the current privilege level.

---

## `ps`

Lists running processes and their process IDs.

```text
meterpreter > ps
```

The PID can be used when performing process migration.

---

## `migrate`

Moves the Meterpreter session into another process.

```text
meterpreter > migrate <PID>
```

### Why migrate?

* Potentially improves session stability.
* Allows interaction with another process.

### Warning

Migrating into a lower-privileged process can result in **loss of privileges**.

---

## `hashdump`

Retrieves Windows SAM database password hashes.

```text
meterpreter > hashdump
```

Windows password hashes may be represented using the **NTLM** format.

These hashes can be relevant to:

* Password recovery
* Credential analysis
* Authorized Pass-the-Hash testing

---

## `search`

Searches for files on the target.

```text
meterpreter > search <pattern>
```

Useful for locating:

* CTF flags
* Configuration files
* Sensitive documents
* Potential credential-related files

---

## `shell`

Opens a normal command-line shell.

```text
meterpreter > shell
```

Return to Meterpreter with:

```text
CTRL + Z
```

---

# Important Commands

For quick revision:

```text
help
getuid
sysinfo
ps
getpid
migrate
pwd
ls
cd
search
cat
upload
download
shell
hashdump
background
sessions
exit
```

---

# Key Takeaways

1. **Meterpreter is a Metasploit post-exploitation payload.**
2. It provides an interactive agent on a target system.
3. It can operate primarily in memory.
4. Meterpreter supports both **staged and inline payloads**.
5. Available commands vary between Meterpreter versions.
6. `help` should be used to identify available commands.
7. `getuid` identifies the current user.
8. `ps` displays running processes.
9. `migrate` moves Meterpreter to another process.
10. `search` helps locate files of interest.
11. `hashdump` retrieves Windows SAM hashes.
12. `shell` provides access to a normal command shell.
13. Meterpreter's stealth mechanisms **do not guarantee evasion** against modern security tools.

---

# Defensive Perspective

From a blue-team perspective, defenders should monitor for:

* Suspicious process injection or migration
* Unexpected encrypted outbound connections
* Abnormal command-shell activity
* Credential dumping
* SAM/NTLM hash access
* Suspicious memory execution
* Unusual screenshots, keylogging, webcam, or microphone access
* Known Metasploit/Meterpreter behavioral indicators

Detection should combine:

**Endpoint telemetry + Process monitoring + Network monitoring + EDR + Authentication logs**

---

# Lab Safety

All Meterpreter activities should be performed only against:

* Your own systems
* Authorized penetration-testing environments
* CTF/lab machines
* Systems for which you have explicit permission

Do not use these techniques against unauthorized systems.

---

# Learning Resources

* Metasploit Framework documentation
* TryHackMe Metasploit learning rooms
* MITRE ATT&CK
* Official Meterpreter/Metasploit documentation

---

# Conclusion

This lecture provided a practical introduction to **Meterpreter and Metasploit post-exploitation**.

The most important skills covered were understanding Meterpreter architecture, identifying payload variants, using core commands, interacting with the file system and network, enumerating processes, understanding privileges, and performing common post-exploitation tasks.

> **Learning cybersecurity responsibly means practicing offensive techniques in controlled and authorized environments.**

---

## Topics

`Cybersecurity` `Ethical-Hacking` `Penetration-Testing` `Metasploit` `Meterpreter` `Post-Exploitation` `Red-Team` `TryHackMe` `InfoSec`
