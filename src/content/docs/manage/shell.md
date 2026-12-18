---
title: Run Shell Commands
description: Run simple shell commands inside your pod to inspect files, check disk usage or run an app's own command-line tools.
sidebar:
  label: Shell
  order: 6
---

Sometimes the quickest way to find out what's going on inside a pod is to look around from the inside. The Shell lets you run simple commands directly in your pod's app container, right from the dashboard.

We don't allow direct SSH access to pods, so the Shell is the closest you get to it. It runs a few general Linux commands, plus a few commands specific to each app for common maintenance and troubleshooting tasks. Check the [App Help](/apps) page for your app to see which app-specific commands you can run in the Shell.

## Opening the Shell

:::caution
Commands run with the app's permissions and can modify or delete your data. Take a [backup](/manage/backup) before running anything that changes files or the database, and only run commands you understand. We can't undo changes made via the Shell.
:::

1. Make sure the pod is running. Resume it first via *More > Resume Pod* if it's paused.
2. On your pod card, open *Troubleshooting > Shell*.

   <img class="screenshot" src="/manage/shell/pikapods-shell-1-open-from-pod-card.webp" alt="Pod card with the Shell link under Troubleshooting highlighted" width="1600" height="626" loading="lazy" />

3. Enter a command and run it. The output is shown below the command. If the command asks a question, an answer field appears below the output. Type your answer and press Enter.

   <img class="screenshot" src="/manage/shell/pikapods-shell-2-run-commands.webp" alt="Shell window showing the output of the ls and ls -lh commands, with the ls -lh command highlighted" width="1600" height="510" loading="lazy" />

Commands run inside the app's container, so they see the same files and environment as the app itself.

## What to Use It For

- **Check disk usage**: Find out what's filling up your storage.
- **Read config and log files**: Check that a config change made via [SFTP](/manage/files) actually landed, or read an app's own log file without setting up an SFTP client.
- **Check environment variables**: Confirm that a value set under *⚙️ Edit Pod Settings* > *Env Vars* reached the app.
- **Run an app's own CLI**: Many apps ship command-line tools for maintenance tasks, such as clearing caches or resetting a password. See the [App Help](/apps) page for your app and the app's official documentation.

Some useful commands to start with:

```sh
df -h            # free and used space
du -sh /data/*   # size of each folder under /data
ls -la /data     # list files, including hidden ones
cat /path/to/config.file
env              # environment variables
```

Folder names differ between apps. Use the same paths you see over [SFTP](/manage/files) as a guide.

## Things to Know

- **One command at a time, not a full shell**: Commands can ask for confirmations and passwords, and you answer them in the Shell. Shells, editors (like `vi` or `nano`), interactive consoles (like `php -a` or `python`) and live views (like `top` or `tail -f`) are blocked.
- **You're already inside the container**: Don't prefix commands with `docker exec`, `docker compose` or similar. Those tools don't exist inside the container. Type only the command itself, so instead of `docker exec mycontainer ls /data`, run `ls /data`.
- **Time limit**: Commands can run for up to 10 minutes. A command waiting for an answer is stopped after 5 minutes without one. You can close the Shell while a command runs and reopen it later.
- **Stopping a command**: Click *Stop* or press Ctrl+C. If you start a new command while another one is still running in the same pod, the Shell offers *Show running command* or *Stop it*.
- **Available tools depend on the app**: Each app runs in its own container image, built by the app's authors. Minimal images may lack common tools like `curl`, `less` or even `bash`. Some apps use *distroless* images that contain little more than the app itself, so even basic commands like `ls` or `cat` won't work. Check the app's documentation for the commands it supports.
- **Changes outside volumes don't persist**: Only files in your pod's persistent volumes (the ones you see over SFTP) survive restarts and updates. Anything else is reset. See [Editing App Files or Source Code](/faq/apps#editing-app-files-or-source-code).

Remember that the app-specific commands you can run differ between apps. Check the [App Help](/apps) page for your app before you start.

If you're stuck, see [Troubleshooting a Pod](/manage/debug) for other checks, or click *Report Issue* on your pod card and include the commands you ran and their output.
