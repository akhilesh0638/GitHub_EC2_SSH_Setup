# GitHub SSH Setup on an AWS EC2 Instance

Configuring Git identity, generating an SSH key pair on EC2, registering it with GitHub, and fixing common remote / push issues.

**Prepared by Akhilesh** · AWS Cloud & DevOps Engineer

---

## Table of Contents

- [Part 1 — Git Identity Setup (First-Time Setup)](#part-1--git-identity-setup-first-time-setup)
- [Part 2 — Generate an SSH Key on Your EC2 Instance](#part-2--generate-an-ssh-key-on-your-ec2-instance)
- [Part 3 — Fixing a Remote That Still Uses HTTPS](#part-3--fixing-a-remote-that-still-uses-https)
- [Part 4 — Pulling Remote Changes with Rebase](#part-4--pulling-remote-changes-with-rebase)

---

## Part 1 — Git Identity Setup (First-Time Setup)

Set the name and email address that will be attached to every commit you make from this machine.

### Set your name and email

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

### View your configuration

List all global Git settings:

```bash
git config --global --list
```

### Change the default initial branch name

```bash
git config --global init.defaultBranch main
```

> **Reference:** [The Ultimate Guide to Git Config](https://www.git-tower.com/blog/the-ultimate-guide-to-git-config)

---

## Part 2 — Generate an SSH Key on Your EC2 Instance

Generate an SSH key pair inside your EC2 terminal, then register the public key with your GitHub account so Git can authenticate over SSH.

### 1. Generate a new SSH key pair

This saves the key pair to the default location, `~/.ssh/id_ed25519`.

```bash
ssh-keygen -t ed25519 -C your_email@example.com
```

### 2. Start the SSH agent and add the key

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

### 3. Copy the public key

```bash
cat ~/.ssh/id_ed25519.pub
```

> ℹ️ Copy the full output, then paste it into GitHub under **Settings → SSH and GPG keys → New SSH key**.

### 4. Test the connection

```bash
ssh -T git@github.com
```

> ✅ A successful connection greets you by your GitHub username instead of asking for a password.

---

## Part 3 — Fixing a Remote That Still Uses HTTPS

If a push fails because the repository remote is still pointing at an HTTPS URL, switch it to SSH. Run these commands from inside your project folder, e.g. `~/deployment/cicd-demo`.

### 1. Change the remote URL to SSH

```bash
git remote set-url origin git@github.com:akhilesh0638/CICD-Demo-code.git
```

### 2. Push your code again

```bash
git push -u origin main
```

> ⚠️ Only use `--force` if you're certain you want to overwrite the remote branch's history — it can discard other people's commits.

```bash
git push -u origin main --force
```

---

## Part 4 — Pulling Remote Changes with Rebase

Use this workflow when GitHub has commits your local branch doesn't, and you want a clean, linear history instead of a merge commit.

### 1. Pull the remote changes

Fetches and replays the remote history onto your local branch.

```bash
git pull origin main --rebase
```

### 2. Resolve conflicts, if any

```bash
git add .
```

Stage any files you resolved conflicts in, then continue the rebase:

```bash
git rebase --continue
```

### 3. Push your changes

```bash
git push origin main
```
