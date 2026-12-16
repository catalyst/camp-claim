# camp-claim

Organization-level claim manifest for Catalyst's Moodle plugins on
[CAMP](https://camp-registry.org) (Community Archive of Plugins for Moodle).

## What this is

This repository contains a single file, [`camp-claim.yml`](./camp-claim.yml),
which claims Catalyst's listed Moodle plugins on camp-registry.org at the
organization level. Claiming records the accountable maintainers, a
security contact, and disclosure labels for our plugins so that they are
suitably credited and users can be notified of updates.

It contains no plugin code — only the claim manifest.

## How it works

CAMP watches this manifest. Once the organization claim has been processed,
any change to `camp-claim.yml` (maintainers, security contact, labels)
propagates to all claimed Catalyst entries, and newly listed Catalyst
plugins are claimed automatically on the next sweep.

## Maintaining the manifest

- `maintainers` — GitHub accounts accountable for the plugins, shown on each listing.
- `security-contact` — where security reports should go (private vulnerability reporting on this repo).
- `labels` — default disclosure labels applied to every claimed plugin.
- `overrides` — per-component exceptions (optional).
- `exclude` — components not to claim (optional).

To un-claim or remove an entry, open an issue on
[camp-index](https://github.com/camp-registry/camp-index) — this cannot be
done by editing the manifest alone.
