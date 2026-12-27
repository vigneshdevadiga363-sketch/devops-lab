# devops-lab

Follow one change: "Add Password Reset" to a shopping app
Stage	DevOps work	Common tools	If it fails
Plan	Agree how many reset emails we expect per hour	Jira	Reduce scope Product + dev lead
Code	Protect the main branch, require a review	Git	Fix in the pull request Developer 
Build	Create one versioned image but keep the email service key out of the image 	Docker	Stop the pipeline Dev + platform
Test	Run automated tests rest features works properly	GitHub Actions, Jenkins	Block the merge QA + dev 
Release	Store and approve the image and note whether the database change can be undone	Registry	Keep the old version Platform
Deploy	Send to 5% of users first and check that links work on both old and new versions	Argo CD, Kubernetes	Roll back Platform
Operate	Watch errors and speed Alert if reset emails fail or suddenly drop	Prometheus, Grafana	Alert and restore Platform

QA Test Cases
An expired link is rejected
A link works only once
The old password stops working after the reset
The page doesn't reveal whether an email is registered


"When a server powers on, the firmware checks the hardware and finds the boot disk. The bootloader, usually GRUB, loads the Linux kernel. The kernel starts, sets up the hardware and mounts the root file system. Then it starts systemd as PID 1, and systemd starts the services that are enabled.

In a lab, I created a systemd service for a small Python app. It ran as a limited user, restarted after a crash and came back by itself after a restart. If a service doesn't come up, I check systemctl status, then the logs with journalctl -u."

Problem: Ubuntu on WSL failed with 0x80040321.
Cause: The WSL feature wasn't active because Windows updates were pending.
Fix: Installed the updates and restarted.
Lesson: Look up the exact error code before reinstalling anything

