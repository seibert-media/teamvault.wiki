We use [huey](https://huey.readthedocs.io/en/latest/) to run background jobs. This requires you to run a second process, in parallel to TeamVault itself. You can launch it via `manage.py`:

    teamvault run_huey

These background jobs perform periodic background tasks that handle automatic maintenance of secret shares:
  
  - Expired shares are automatically deleted once their expiry date has passed.
  - Unused shares are automatically revoked after a configurable number of days without access.

  Without a running huey process, these cleanup tasks will not execute and expired or unused shares will accumulate
  indefinitely.