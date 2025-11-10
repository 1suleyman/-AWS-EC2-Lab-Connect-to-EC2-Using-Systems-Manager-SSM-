# 🧩 AWS EC2 Lab – Connect to EC2 Using Systems Manager (SSM)

In this lab, I learned how to **use AWS Systems Manager (SSM)** to securely connect to EC2 instances **without SSH keys**, **bastion hosts**, or **VPNs**.
I explored both **console-based Session Manager** and **CLI-based SSM sessions**, installed the required plugin locally, and compared SSM’s benefits over traditional SSH access.

---

## 📋 Lab Overview

**Goal:**

* Launch an EC2 instance with **SSM Agent** pre-installed.
* Connect to the instance using **Session Manager** via the console and CLI.
* Understand how **SSM removes the need for SSH keys**.

**Learning Outcomes:**

* Learn how SSM enables **secure, auditable** instance access.
* Configure IAM instance profiles for SSM connectivity.
* Use both **AWS Management Console** and **CLI** to start SSM sessions.
* Recognize how SSM improves security by eliminating open SSH ports.

---

## 🛠 Step-by-Step Journey

### Step 1 – Log In & Set Region

Logged into the **AWS Management Console** with provided credentials.
Set region to **US East (N. Virginia)** → `us-east-1`.
✅ Environment ready.

---

### Step 2 – Launch EC2 Instance with SSM Support

1. Navigate to **EC2 → Launch Instance**.
2. Configure:

   * **Name:** `app1`
   * **AMI:** Amazon Linux 2 (contains SSM Agent by default)
   * **Instance Type:** `t2.micro`
   * **VPC/Subnet:** Default
   * **Auto-assign Public IP:** Enabled
   * **IAM Instance Profile:** `EC2LabInstanceProfile`
   * **Key Pair:** (Optional) – not required for SSM
3. Leave all other settings as default and **launch the instance**.

✅ EC2 instance `app1` successfully launched.

---

### Step 3 – Connect via AWS Console (Session Manager)

1. Navigate to **Systems Manager → Session Manager**.
2. Click **Start Session → Select app1 → Start Session**.
3. Once connected, verify the session:

   ```bash
   pwd
   whoami
   ```

✅ SSM Session Manager connected successfully through the browser.

---

### Step 4 – Install the SSM Plugin Locally (for CLI Access)

On your local machine (or lab terminal):

```bash
curl "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_64bit/session-manager-plugin.deb" -o "session-manager-plugin.deb"
sudo dpkg -i session-manager-plugin.deb
```

Verify installation:

```bash
session-manager-plugin
```

✅ Output: *Session Manager plugin was installed successfully.*

---

### Step 5 – Connect via AWS CLI

Run:

```bash
aws ssm start-session --target <INSTANCE_ID>
```

(Replace `<INSTANCE_ID>` with your EC2 instance ID from the console.)

✅ CLI connection established — same terminal access as SSH, but via SSM.

---

### Step 6 – Compare SSM vs SSH

**Question:** How is SSM useful compared to SSH-based connection?
✅ Answer: **All of the above**

* No bastion or VPN needed
* Role-based access control via IAM
* More secure and fully auditable connections

**Question:** Which task cannot be performed by SSM?
✅ Answer: **Creating TCP-based tunneling**

---

## 🏁 End of Lab

### ✅ Key Commands Summary

| Task                                   | Command                                        |
| -------------------------------------- | ---------------------------------------------- |
| Install SSM plugin (Ubuntu)            | `sudo dpkg -i session-manager-plugin.deb`      |
| Verify plugin                          | `session-manager-plugin`                       |
| Start SSM session (CLI)                | `aws ssm start-session --target <INSTANCE_ID>` |
| Check working directory inside session | `pwd`                                          |
| Exit session                           | `exit`                                         |

---

### 💡 Notes / Tips

* **SSM Agent** comes pre-installed on Amazon Linux 2 and newer Amazon Linux 2023 AMIs.
* Use **IAM roles** (e.g., `AmazonSSMManagedInstanceCore`) to authorize SSM.
* **No inbound ports** (like 22/SSH) need to be opened in security groups.
* Every session is logged in **CloudTrail** and **CloudWatch Logs** for auditing.
* Ideal for managing **private EC2 instances** in isolated VPCs.

---

### ✅ References

* [AWS Systems Manager Session Manager Documentation](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
* [Install Session Manager Plugin for the AWS CLI](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html)
* [Amazon SSM Agent on EC2 Instances](https://docs.aws.amazon.com/systems-manager/latest/userguide/ssm-agent.html)
