### <u>**SELinux**</u>

- **SELinux = Security-Enhanced Linux**
- SELinux is a Linux security mechanism that provides an additional layer of access control using security policies.
- SELINUX has mainly 3 modes:
    
    
    | Mode | Behaviour |
    | --- | --- |
    | Enforcing | Policies are enforced; unauthorized access is denied. |
    | Permissive | Access is allowed, but policy violations are logged. |
    | Disabled | SELinux protection is disabled. |
- `getenforce` → To display current SELINUX mode
- `setenforce 0` → **Permissive mode**
- `setenforce 1` →  **Enforcing mode**

### <u>**Check SELinux status:**</u>

There are two very important commands:

- `getenforce` → Displays the current operating mode.
- `sestatus` → Displays detailed SELinux information.

---

→ `setenforce` changes the mode at runtime. It does not permanently change the configuration across reboots.

---

### <u>**Permanent SELinux configuration:**</u>

- SELinux configuration is stored in: **/etc/selinux/config**
- Find: `SELINUX=enforcing` → then change

---

### <u>**SELinux Context:**</u>

- Every file, directory and process can have an SELinux security context.
- The format is:  `SELinux_User:SELinux_Role:SELinux_Type:Security_Level`

---

### <u>**To check SELinux contexts:**</u>

| Command | Purpose |
| --- | --- |
| `ls -Z` | File context |
| `ls -Zd` | Directory context |
| `ps -eZ` | Process context |
| `id -Z` | Current user context |

---

### <u>**Changing SELinux contexts —** `chcon`</u> :

You can change its context using: `chcon -t <TYPE> filename`

Example: `chcon -t user_tmp_t /root/testfile`

Verify: `ls -Z /root/testfile`

To change the context recursively: `chcon -R -t user_tmp_t /root/testdir`

**Important:** `chcon` directly changes the label. It doesn't create a persistent rule in the SELinux file-context database.

---

### <u>**Restoring default contexts —** `restorecon`</u> :

Suppose someone accidentally changes the SELinux context of a file.

You can restore its default context using: `restorecon <filename>`

Verbose output: `restorecon -v <filename>`

For an entire directory: `restorecon -Rv /root/testdir` (-R → Recursive)

---

### <u>**Permanent context management —** `semanage fcontext`</u> :

Suppose your company hosts a website in a custom directory:

```
/web
```

Apache needs to read website files from this location.

Simply changing the file context using `chcon` is not a reliable permanent configuration.

We use `semanage fcontext` to define persistent file-context rules.

- First, add the rule:
    
    ```bash
    	semanage fcontext -a -t httpd_sys_content_t '/web(/.*)?'
    ```
    
    Then apply the rule:
    
    ```bash
    restorecon -Rv /web
    ```
    
    Verify:
    
    ```bash
    ls -Zd /web
    ```
    
    The directory should now have the `httpd_sys_content_t` type.
    
- Other useful `semanage fcontext` operations:
    
    ```bash
    # Add a rule
    semanage fcontext -a -t TYPE '/path(/.*)?'
    
    # Modify an existing rule
    semanage fcontext -m -t TYPE '/path(/.*)?'
    
    # Delete a rule
    semanage fcontext -d '/path(/.*)?'
    
    # List file-context rules
    semanage fcontext -l
    ```
    

---

### <u>**RHCSA revision sheet :**</u>

| Command | Purpose |
| --- | --- |
| `ls -Z` | Check file context |
| `ps -eZ` | Check process context |
| `id -Z` | Check user context |
| `chcon -t` | Change SELinux type directly |
| `restorecon -v` | Restore default context |
| `restorecon -Rv` | Restore recursively |
| `semanage fcontext -a` | Add persistent context rule |
| `semanage fcontext -l` | List context rules |

---

---

# <u>SELINUX Boolean:</u>

- Instead of modifying the SELinux policy manually, you can enable a suitable Boolean.
- Think of Booleans as ON/OFF switches for specific SELinux permissions.
    - OFF → Restricted
    - ON → Allowed

- There are four commands you should understand.
    1. **Check a specific Boolean:** `getsebool httpd_can_network_connect`
    2. **List all Booleans:** `getsebool -a` (Displays all available Boolean states)
        
        To find Apache-related Booleans: : `getsebool -a | grep httpd` 
        
    3. **Enable a Boolean temporarily:** `setsebool httpd_can_network_connect on`
    Verify: `getsebool httpd_can_network_connect`
        - This change is not guaranteed to survive a reboot.
    4.  **Enable a Boolean <u>*permanently*</u>:  `setsebool -P httpd_can_network_connect on`**
        
        The `-P` option makes the change persistent across reboots.
        
        To disable it permanently: `setsebool -P httpd_can_network_connect off`
        

### <u>**Discover Booleans using** `semanage`</u> :

- `semanage boolean -l` → It lists Boolean names, their current states, default states and descriptions.
    
    To find a particular Boolean: `semanage boolean -l | grep httpd_can_network_connect`
    

### <u>**Important Booleans to recognize</u> :**

| Boolean | Purpose |
| --- | --- |
| `httpd_can_network_connect` | Allow HTTP services to initiate network connections |
| `httpd_enable_homedirs` | Allow HTTP services to access user home directories when correctly labeled |
| `samba_enable_home_dirs` | Allow Samba access to home directories |
| `use_nfs_home_dirs` | Support using NFS-backed home directories |
| `httpd_can_network_relay` | Allow HTTP services to act as a network relay |

You can find their availability and descriptions on your own machine using `semanage boolean -l`.

## <u>**Practical Lab — SELinux Booleans:**</u>

**Objective:** Inspect and change an SELinux Boolean.

We'll use the Apache network connection Boolean.

**Task 1 — Check current state**

```
getsebool httpd_can_network_connect
```

**Task 2 — Enable temporarily**

```
setsebool httpd_can_network_connect on
```

Verify: `getsebool httpd_can_network_connect`

**Task 3 — Disable temporarily**

```
setsebool httpd_can_network_connect off
```

Verify: `getsebool httpd_can_network_connect`

**Task 4 — Understand permanent configuration**

The permanent enable command is: 

```
setsebool -P httpd_can_network_connect on
```

The permanent disable command is:

```
setsebool -P httpd_can_network_connect off
```

**Task 5 — Explore Apache Booleans**

```
getsebool -a | grep httpd
```

And:

```
semanage boolean -l | grep httpd
```

---

---

# <u>**SELinux Troubleshooting</u> :**

### <u>**What happens when SELinux blocks access?**</u>

- Imagine this situation : 
You have configured an Apache web server.
    - Apache service is running.
    - Linux file permissions are correct.
    - Firewall is allowing HTTP traffic.
    - But the website returns `403 Forbidden`.
    
    One possible reason is SELinux.
    
    Your job as a Linux Administrator is to identify the actual reason rather than randomly changing permissions or disabling SELinux.
    

### <u>**The four most important troubleshooting commands</u> :**

1.  ****`ausearch` **— Find SELinux denials**
    - `ausearch -m AVC -ts recent`
        - `m AVC`: Search AVC messages.
        - `ts recent`: Search recent events.
    - For a more readable output: `ausearch -m AVC -ts recent -i`
    - Other useful variations:
        
        ```bash
        # Today's AVC denials
        ausearch -m AVC -ts today -i
        
        # All AVC denials in audit log
        ausearch -m AVC -i
        ```
        
2. **Check the audit log directly:**
    
    SELinux audit messages are commonly stored here: ***/var/log/audit/audit.log***
    
    Search for denials: `grep "avc: denied" /var/log/audit/audit.log`
    
    Follow new log entries: `tail -f /var/log/audit/audit.log`
    
3.  ****`journalctl` **— Check service logs**
    
    Check recent logs: `journalctl -u httpd --since "10 minutes ago"`
    
    Remember: `journalctl` helps diagnose service failures, while `ausearch` helps identify SELinux audit denials.
    

1.  **<u>`sealert`</u> — Get troubleshooting explanations**
    
    `sealert` provides human-readable explanations of SELinux alerts.
    
    - Check whether it's available: `which sealert`
    - Analyze audit logs: `sealert -a /var/log/audit/audit.log`
        - This can provide explanations and possible solutions.

### <u>**How to fix SELinux denials</u> :**

**Case 1: Incorrect file context**

Solution: Fix the file label. For standard Apache content:

```
restorecon -Rv /var/www/html
```

For a custom website directory:

```
semanage fcontext -a -t httpd_sys_content_t '/web(/.*)?'

restorecon -Rv /web
```

**Case 2: Required Boolean is disabled**

Example: Apache genuinely needs permission to connect to an external application.

Check:

```
getsebool httpd_can_network_connect
```

When the application requirement is confirmed:

```
setsebool -P httpd_can_network_connect on
```

**Case 3: Incorrect port label**

Suppose Apache is configured to listen on port `8080`.

Check permitted HTTP ports:

```
semanage port -l | grep http_port_t
```

If TCP port 8080 is not already assigned to an incompatible SELinux port type, add it:

```
semanage port -a -t http_port_t -p tcp 8080
```

Verify:

```
semanage port -l | grep http_port_t
```

This tells SELinux that TCP port 8080 is an HTTP port.

### <u>**The troubleshooting workflow you should memorize</u> :**

**Production-style SELinux troubleshooting**

1. **Check SELinux mode**
    
    ```
    getenforce
    ```
    
2. **Check whether the service is running**
    
    ```
    systemctl status httpd
    ```
    
3. **Search for SELinux denials**
    
    ```
    ausearch -m AVC -ts recent -i
    ```
    
4. **Apply the appropriate correction**
    
    Use `restorecon`, `semanage fcontext`, `setsebool` or `semanage port`, depending on the problem.
    
5. **Test the application again**
    
    ```
    systemctl status httpd
    curl -I http://localhost
    ```
    

## <u>**Practical Lab — Create and Fix a Real SELinux Denial</u> :**

**Step 1 — Install Apache**

```
dnf install -y httpd
```

**Step 2 — Create a website**

```
mkdir -p /var/www/html

echo "SELinux Lab Successful" > /var/www/html/index.html
```

Set the correct default context:

```
restorecon -Rv /var/www/html
```

**Step 3 — Start Apache**

```
systemctl enable --now httpd
```

Check:

```
systemctl status httpd
```

Test:

```
curl http://localhost
```

**Step 4 — Intentionally create an SELinux problem**

- Change the file's SELinux type: `chcon -t default_t /var/www/html/index.html`
- Verify: `ls -Z /var/www/html/index.html`
- Now test Apache: `curl -i http://localhost`
- You should get an HTTP 403 response because Apache is no longer allowed to read the file under the normal targeted policy.

**Step 5 — Investigate the denial**

```
ausearch -m AVC -ts recent -i
```

Look for an entry involving:

```
comm="httpd"
denied { read }
tcontext=...:default_t:...
```

**Step 6 — Fix the actual problem**

```
restorecon -v /var/www/html/index.html
```

Verify:  `ls -Z /var/www/html/index.html`

Retest:

```
curl http://localhost
```

Apache should serve the page successfully again.

### <u>**RHCSA command revision</u> :**

| Command | Purpose |
| --- | --- |
| `ausearch -m AVC -ts recent -i` | Search recent SELinux denials |
| `sealert -a` | Analyze SELinux alerts |
| `journalctl -u httpd -xe` | Investigate Apache service errors |
| `grep "avc: denied"` | Search audit logs |
| `restorecon -Rv` | Restore default labels |
| `semanage fcontext -a` | Add persistent file-context mapping |
| `semanage port -l` | List SELinux port mappings |
| `setsebool -P` | Change a Boolean permanently |

### <u>**Final RHCSA SELinux Cheat Sheet</u> :**

| Requirement | Command |
| --- | --- |
| Check mode | `getenforce` |
| Detailed status | `sestatus` |
| Change mode | `setenforce 1` |
| File context | `ls -Z` |
| Process context | `ps -eZ` |
| Restore labels | `restorecon -Rv` |
| Persistent file label | `semanage fcontext -a` |
| List Booleans | `getsebool -a` |
| Permanent Boolean | `setsebool -P` |
| Check port labels | `semanage port -l` |
| Add port label | `semanage port -a` |
| Find denials | `ausearch -m AVC -ts recent` |

### <u>**Final SELinux Exam Challenge**</u>

Ab theory nahi. Ye 5 tasks solve karo without looking at notes.

**Task 1.** Create /web and permanently assign httpd_sys_content_t to it.

⇒ `mkdir -p /web;` 
    `semanage fcontext -a -t httpd_sys_content_t  ‘/web(/.*)?;` 
    `restorecon -Rv /web`

**Task 2.** Allow Apache to write to /web/uploads.
⇒ `semanage fcontext -a -t httpd_sys_rw_content_t '/web/uploads(/.*)?'`

**Task 3.** Permanently enable Apache network connections.
⇒`setsebool -P httpd_can_network_connect on`

**Task 4.** Allow Apache to use TCP port 8080 through SELinux.
⇒ `semanage port -a -t http_port_t -p tcp 8080`

**Task 5.** Find recent SELinux AVC denials.
⇒ `ausearch -m AVC -ts recent -i`
