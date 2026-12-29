---
title: "My backup was set for every night. The newest file was 9 days old"
seo_title: "How to notice when a cron backup stops running"
date: 2027-01-19
draft: true
description: "A cron backup job stopped for 9 days and nothing told me. How I found it, a systemd timer that catches up on missed runs, and what to check in yours."
topic: "Backups"
why: "A backup can stop working for days before anyone notices."
---

On December 25 I wanted to know one simple thing: when are my notes backed up? The schedule said every night at 3:00. The newest file was from December 16. Nine days of notes existed in one place, on one disk.

I had tested this backup. I set it up on December 15, downloaded the first copy, decrypted it and compared it with the originals. It was identical. It ran once more that night. Then it stopped, and nothing told me.

## Why nothing told me

It was a cron job. Cron starts a command at a set time. If the computer is off or asleep at that minute, the run is skipped, and cron doesn't try again later.

That my computer was asleep was only a guess, so I read the system logs. On each of the next 9 nights the computer was asleep before 2:45 and woke up after 7:50. This is the first of them:

```text
Dec 17 02:10:43 suspend entry
Dec 17 10:17:54 suspend exit
```

The backup was set for 3:00. The only night it ran on schedule was December 16, and of those 10 nights it was the only one when the computer stayed on.

A job that fails can at least leave an error. A job that never starts leaves nothing. The log just ended on a good line:

```text
2026-12-16 03:00:45 Off-site: (encrypted, checked)
```

(File name shortened.)

## So I looked at the others

The backup of a second app had stopped on the same day.

The next one was worse. The backup of my CRM's development database had been failing since June. Its log had the same error 90 times since the last good copy, because the database container it needed was gone. It was test data and nothing was lost, but I had 90 chances to notice.

That left the one that matters, the CRM's live database on another server.

## The one that worked

It had run that same night at 2:15, with a checksum next to the file. But every copy was on the same disk as the database. If that disk died, the database and all its backups would go together.

## What I changed

The jobs on my computer are systemd timers now. One line makes the difference:

```ini
[Timer]
OnCalendar=*-*-* 03:00:00
Persistent=true
```

With `Persistent=true`, a run missed while the computer was off starts when it's back. I tested it by setting the last run to 2 days ago and switching the timer on. The backup started right away.

The live database now gets a second copy every night. My computer downloads the newest backup, checks it, encrypts it with gpg and uploads it to Google Drive with rclone, a free command-line tool that copies files to cloud storage. Google only gets the encrypted file. If the newest backup is more than 2 days old, the script stops with an error and shows a notification. That's the message I didn't get for 9 days.

## The first two nights

The first real night, the fix failed. The computer woke up at 12:04 and all three backups started at once, as they should. Two worked. The copy of the CRM database stopped with "Network is unreachable", because Wi-Fi came back 5 seconds later. I had a step that waits for the network, but it said the network was ready when it wasn't.

Now each job waits until the server it needs really answers. The next night the computer slept from 2:17 to 11:40. The jobs waited 12 seconds for the network, and all three were done in less than half a minute, without me.

## The alert was not enough either

By then I had a fourth backup job, and alerts on two of the four. They were a line inside each script, sent when the script noticed an error. But a script that hangs and gets stopped never reaches that line. And I had never seen one of those alerts for real.

So now the system watches the job from outside. One line in each service, with a small script behind it that shows the notification:

```ini
[Unit]
OnFailure=backup-alert@%N.service
```

Then I made all four jobs fail on purpose, before they touched a backup, and got four notifications. I also made one hang, with the time limit set to 3 seconds. That one was reported too.

It still can't tell me about a job that never starts. For that I look at the date of the newest file.

## The test

I downloaded the copy from Google Drive, decrypted it and compared it with the file on the server. It was identical. But an identical file only shows that the upload worked. I still didn't know if I could get a database out of it.

My [services page](/services/) offers a plan with a restore test every month, not only "the backup ran". The last one in my notes for my own CRM database was from May 29. I was asking businesses to pay for a check I had skipped on my own system for almost seven months.

So I wrote a small script that does what I would have to do on a bad day. It takes the newest copy from Google Drive, decrypts it and loads it into an empty PostgreSQL database on my computer. Then it counts the rows in every table and compares them with the backup file. The live database isn't touched.

```text
1. Downloaded from Drive: crm-20261228-021501.sqlc.gpg (145987 bytes)
2. Empty temporary database: 16.14
3. Restored without errors
4. Tables: 75, with data: 28, rows: 1833; every table has the same number of rows as the dump
5. Constraints not valid: 0, indexes not valid: 0, foreign keys: 157
PASSED in 10 seconds. The temporary database is removed.
```

(File name changed.)

The data comes back. I haven't started the CRM itself on the restored database, so that part is still untested.

## Check yours

- What is the date on the newest backup file? Look at the file, not at the schedule.
- Is there a copy that isn't on the same disk as the original?
- If a backup doesn't run tonight, who finds out, and how?
- When did somebody last restore one?

If you want me to check yours, it's part of the [tech check](/services/#tech-check) on my services page. Or message me on [LinkedIn](https://linkedin.com/in/troshenkov-d).
