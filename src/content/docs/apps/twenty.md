---
title: Twenty CRM
description: "Tips and fixes for running Twenty CRM on PikaPods: rerunning a failed upgrade from the Shell and checking the upgrade status."
---

Twenty is an open-source CRM for managing contacts, companies, deals and custom objects. Running [Twenty on PikaPods](https://www.pikapods.com/apps/twenty)? These notes cover a few things worth knowing. For anything not covered here, see the [official Twenty docs](https://docs.twenty.com/).

## Fix Failed Updates

Twenty runs database migrations when it starts on a new version. If your pod shows an error or doesn't load after an update, a migration may not have finished. You can rerun the upgrade from your pod's [Shell](/manage/shell) to see the exact error:

1. Make sure the pod is running, then open *Troubleshooting > Shell* on your pod card.
2. Clear the cache:

   ```sh
   yarn command:prod cache:flush
   ```

3. Rerun the upgrade. This is safe to repeat: if the database is already up to date, it does nothing.

   ```sh
   yarn command:prod upgrade
   ```

4. Check that all upgrade steps completed:

   ```sh
   yarn command:prod upgrade:status
   ```

5. Restart the pod via *More > Restart*.

If the upgrade keeps failing, click *Report Issue* on your pod card and include the output of the upgrade command.

:::note
Paused pods don't receive updates. If a pod stays paused across many Twenty releases, the upgrade may fail when you resume it, because Twenty expects versions to be applied in order.
:::
