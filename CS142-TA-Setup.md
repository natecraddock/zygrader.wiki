We use zygrader for a couple of reasons:
* It is much more efficient than using the zyBooks interface for grading. Especially when grading multi-file or multi-part assignments.
* It ensures that student submissions are "locked" when in the grading process. This prevents double-grading.
* We can download all student submissions to a single place for analysis.

Some of these features require us to access a shared database of information. Rather than setup a server, we require all users to be connected to a CS Lab machine, either physically or remotely.

# Remote Machine access (SSH)
If you are not working in the physical labs, you will need to use SSH to connect. The CS department has a server (schizo) that will assign you a random machine over SSH. There is also VPN access, but I'm not going to explain that. To connect to SSH, open your terminal on your machine. On Windows it's called `Command Prompt` and on a Mac it's called `Terminal`. Once inside, type the following to connect.

```
ssh netid@schizo.cs.byu.edu
```

This will prompt you for your CS department machine password, not your BYU CAS password. If you have never setup one before, it will be your 9 digit student ID number (no dashes). You will be asked to create a new strong password if you are making a new account.

# Zygrader Setup
Once on a physical machine (with a terminal open) or connected over SSH, it is time to install and setup zygrader. These steps only need to be done once; zygrader will automatically install new updates when available.

Visit the [Readme](https://github.com/natecraddock/zygrader#installation) to view the installation and setup instructions. You will need to run the first command (wget) to install the latest stable release of zygrader.

After setup, you need to point zygrader to our shared database. This only needs to be done once.

```
python -m zygrader --set-data-dir /users/groups/cs142ta/tools/zygrader/zygrader_data/
```

If you have setup an alias, then you can replace `python -m zygrader` with `zygrader`.

# Zygrader
The first time you open zygrader, it will ask you for your zybooks email and password. You are welcome to save this (to your account and encrypted) if you want, or you can be prompted for your password each time you start zygrader.
