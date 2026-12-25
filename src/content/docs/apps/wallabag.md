---
title: Wallabag
description: "Tips and fixes for running Wallabag on PikaPods: turning off email two-factor authentication from the shell."
---

Wallabag is a self-hosted read-it-later app that saves web articles so you can read them later, without ads or distractions. Running [Wallabag on PikaPods](https://www.pikapods.com/apps/wallabag)? These notes cover a few things worth knowing. Anything else is covered in the [official Wallabag docs](https://doc.wallabag.org/).

## Disable Email Two-Factor Authentication

If you can't log in because email two-factor authentication (2FA) codes don't arrive, you can turn off email 2FA from your pod's [Shell](/manage/shell). This only changes that one setting and does not touch your saved articles.

:::caution
The steps below edit the database directly. Make the backup in step 4 before you run the `UPDATE` command, so you can put the old database back if anything goes wrong. To restore it, run `cp data/db/wallabag.sqlite.bak data/db/wallabag.sqlite` from the same folder, then restart the pod with *More > Restart*.
:::

1. Start the pod and wait until the login page loads.
2. Open *Troubleshooting > Shell* on your pod card and go to the Wallabag folder:

   ```sh
   cd /var/www/wallabag
   ```

3. Find your username:

   ```sh
   php bin/console wallabag:user:list --env=prod
   ```

4. Make a backup of the database:

   ```sh
   cp data/db/wallabag.sqlite data/db/wallabag.sqlite.bak
   ```

5. Turn off email 2FA. If your username is not `wallabag`, change it at the end of the command:

   ```sh
   php bin/console dbal:run-sql --env=prod "UPDATE wallabag_user SET emailTwoFactor = 0 WHERE username = 'wallabag'"
   ```

   You should see `1 rows affected`.

6. Confirm the change, again using your own username:

   ```sh
   php bin/console wallabag:user:show wallabag --env=prod
   ```

   The line `2FA (email) activated` should now say `no`.

7. Log in again. If you still see the old error page, try a private browser window or restart the pod once with *More > Restart*.
