# 🎄 Kris Kringle

**Kris Kringle is closed. It's now [Ahlan](https://ahlan.jacobhanania.com/).** Every page here sends people there, and groups and wish lists have moved.

It was a Secret Santa site for families and other groups. People signed in with an emailed code, saw who they were buying for, read that person's wish list, and kept their own.

## What's here

| Part | What it is now |
|---|---|
| `index.html`, `404.html` and the other pages | The "Kris Kringle is now Ahlan" page, so old links still lead somewhere |
| `CNAME` | The old address, served by GitHub Pages from `main` |
| `supabase/migrations` | The old database structure, kept for reference |
| `supabase/functions` | The old email functions, kept for reference |
| `.github/workflows/keep-awake.yml` | A daily ping that keeps the free database from pausing. Ahlan has its own, so this one can stop |

The old site's pages are in this repository's history, up to commit `edc10a0`.

**Don't run the migrations or deploy the functions.** Ahlan uses the same database project, and they could collide with what's there.

## How it worked

- **The draw** shuffled everyone, placed the person with the fewest options first, and backed up on dead ends. It found a valid draw whenever one existed, and the database checked it again before saving.
- **The database** was [Supabase](https://supabase.com). Tables couldn't be read directly. Signed-in people could only call functions, and each one checked their place in the group.
- **Emails** went out through [Resend](https://resend.com).

## Keep private things out

This repository is public. Names, email addresses, group data, passwords and secret keys don't belong in it. The database address and publishable key in `config.js` are designed to be public.
