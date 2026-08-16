<!-- foundation:identity -->
# Blankpage

A mobile-first notepad that hides each sentence as you finish it, so writers push through first drafts without re-reading notes are encrypted zero-knowledge with the user's own passphrase. Simple enou

- Site: https://blankpage.api.holode.xyz
- Support: support@blankpage.api.holode.xyz
<!-- /foundation:identity -->

## What this is

A mobile-first notepad that hides each sentence as you finish it, so writers push through first drafts without re-reading; notes are encrypted zero-knowledge with the user's own passphrase. Simple enough to use one-handed on a phone.

## Who it is for

- writer (guest or signed-in, writes drafts in focus mode)
- subscriber (paid Pro plan)
- admin (storefront management)

## Main features

- **write-note** — Open a blank page, type; when you advance (Enter / tap next), the previous sentence fades away and stays hidden until you choose to review
- **unlock** — Enter vault passphrase; notes decrypt in the browser and are readable only while unlocked
- **grammar-check** — Inline autocorrect suggestions for obvious grammar/typo issues as you write, applied with one tap
- **manage-notes** — List, search titles, delete; tapping a note reopens it in focus mode
- **upgrade** — Guest-first storefront checkout to subscribe to Blankpage Pro (unlimited notes, advanced grammar, offline mode)

## Core entities

- User
- Note
- Subscription

## Included foundation modules

- storefront

## Run locally

```bash
bundle install
bin/rails db:prepare
bin/dev
```

Requires Ruby, PostgreSQL, and the usual Rails toolchain. See `bin/setup` if present.

## Demo

A demo user with 3 notes encrypted under a known demo passphrase, showing focus mode with hidden sentences and a Pro plan product in the storefront

## Deploy notes

Production `config.hosts` is derived from `domain` in `config/foundation.yml`. Keep that value aligned with the real host or every request will 403.
