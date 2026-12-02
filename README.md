# Day 01 — Operating Systems & User Account Forensics

## 📌 Overview & Scenario
Wareville was evacuated at **18:00 on November 30**, leaving McSkidy's workstation (running **ElfOS**, a Windows-like operating system) unattended until **08:00 on December 1**. Suspecting unauthorized access during the night, the objective of this challenge is to audit local user accounts, inspect Windows security logs, cross-reference legitimate alibis, and lock out the rogue administrator account.

## 🛠️ Tools & Concepts Used
* **Tools:** Local Users and Groups (`lusrmgr.msc` equivalent), Windows Event Viewer (`eventvwr.msc` equivalent)
* **Concepts:** Principle of Least Privilege (PoLP), Windows Built-in Groups (`Users` vs. `Administrators`), Security Log Auditing, Incident Containment (Account Disabling)
* **Key Windows Event IDs:**
  * `4720`: A user account was created
  * `4624`: An account was successfully logged on

---

## 🔍 Investigation & Walkthrough

### Step 1: Enumerating Local Users & Privileged Groups
1. Opened **Local Users and Groups** on the desktop and inspected the **Users** folder to list all existing accounts on the workstation (including inactive resident accounts and built-in accounts like `Administrator` and `Guest`).
2. Navigated to **Groups → Administrators** to identify which accounts held elevated privileges ("the master key") capable of modifying system settings and managing other users.

### Step 2: Auditing Account Creation (`Event ID 4720`)
1. Launched **Event Viewer** and opened the **Security** log.
2. Applied a filter (`Filter Current Log...`) for **Event ID `4720`** to track newly provisioned accounts.
3. Inspected the event details pane to identify newly created users and see which account created them.

### Step 3: Reviewing After-Hours Logins (`Event ID 4624`)
1. Updated the Security log filter to **Event ID `4624`** (Successful Logon).
2. Filtered the timeline to focus on authentication events occurring between **18:00 on 30/11/2026** and **08:00 on 01/12/2026** (while Wareville was empty).
3. Compiled a list of all active accounts from Steps 2 and 3 as initial suspects.

### Step 4: Cross-Referencing Alibis
To eliminate false positives, I reviewed internal communications via the **Notice Board** and **Mail** apps on the desktop:
* **Vihari:** Confirmed legitimate activity (recognized as *Employee of the Month*).
* **Buzz:** Confirmed legitimate account creation/onboarding (the *new intern*).
* **Betti Dangs (`betti_user` / imposter account):** Found no operational justification, notice, or email authorizing their creation or after-hours administrative activity.

### Step 5: Containment (Disabling the Rogue Account)
1. Returned to **Local Users and Groups → Users**.
2. Opened the **Properties** of the unauthorized account (`Betti Dangs`).
3. Under the **General** tab, checked **`Account is disabled`** and clicked **Apply** to revoke access immediately without destroying forensic evidence or file ownership metadata.

---

## ✅ Challenge Answers

| Question | Answer |
| :--- | :--- |
| What tells hardware what to do? | `OPERATING SYSTEM` |
| Which group gives an account full control of a Windows machine? | `ADMINISTRATORS` |
| Which tool shows a record of events on a Windows machine? | `EVENT VIEWER` |
| What Event ID shows a successful login? | `4624` |
| Who is the Employee of the Month? | `Vihari` |
| Who is the new intern? | `Buzz` |
| What is the flag you receive after disabling the imposter's account? | `THM{b3tt1_d4ngs_l0ck3d_0ut}` |

---

## 🛡️ Mitigation & Defensive Takeaways
* **Disable vs. Delete:** During an incident response investigation, disabling an account (`Account is disabled`) is preferred over deleting it, as deletion removes the user's Security Identifier (SID) and complicates log correlation and file ownership forensics.
* **Privilege Hygiene:** Regularly audit the local `Administrators` group and enforce the Principle of Least Privilege so standard users cannot create new privileged accounts.
* **Monitor Built-in & Dormant Accounts:** Inactive accounts (such as former residents' profiles or the built-in `Administrator` and `Guest` accounts) should be disabled by default and monitored via SIEM alerts for `Event ID 4720` and `Event ID 4624` outside business hours.
