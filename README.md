# devops-lab

Follow one change: "Add Password Reset" to a shopping app
Stage	DevOps work	Common tools	If it fails
Plan	Agree how many reset emails we expect per hour	Jira	Reduce scope Product + dev lead
Code	Protect the main branch, require a review	Git	Fix in the pull request Developer 
Build	Create one versioned image	Docker	Stop the pipeline Dev + platform
Test	Run automated tests	GitHub Actions, Jenkins	Block the merge QA + dev 
Release	Store and approve the image	Registry	Keep the old version Platform
Deploy	Send to 5% of users first	Argo CD, Kubernetes	Roll back Platform
Operate	Watch errors and speed	Prometheus, Grafana	Alert and restore Platform
