# Advanced-task01-devops-cycle29
Automated Job Scheduling &amp; Lifecycle Management
**Course:** DevOps Engineer Diploma 
**Environment:** Ubuntu (devops-vm)
## Objectives
- Manage Linux scheduling daemons (atd and cron)
- Execute non-interactive one-time background tasks (at)
- Audit and purge queued one-time jobs (atq / atrm)
- Construct multi-frequency recurring schedules (crontab)
- Inspect, validate, and clean up system task schedules
## repository structure
`Menna Ashraf_Advanced task 01 cycle 29.pdf` – full solution with commands, outputs and screenshots
- `screenshots/` – terminal screenshots for every task (`task01.png` … `task09.png`)
## COMMANDS USED 
task 01 - 04 (at,atd) :`which at`, `sudo apt install at -y`, `systemctl status atd`, `echo "date >> /tmp/at-test.txt" | at now + 2 minutes/5 minutes`,`atq`,`atrm job-id` 
task 05 - 09 (cron) : `which cron` , `systemctl status cron` , `crontab -e` ,`crontab -l` , `* * * * * date >> /tmp/cron-test.txt`
