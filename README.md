# Comeback Calendar feed

Weekly, machine-readable schedule of upcoming K-pop, J-pop, C-pop, T-pop and P-pop releases ("comebacks"), used by the Comeback Calendar apps.

**Comeback Calendar** is an Android app: follow your favourite Asian-pop artists, see their upcoming releases and put them on your own calendar. It has no ads and no tracking. If you sign in with Google, it saves your artists and settings in your own Google Drive, in a folder only the app can open. See the [privacy policy](PRIVACY.md).

## The files

| File | What it is |
|---|---|
| [`releases.json`](releases.json) | Upcoming, TBA and recent releases: artist IDs, title, date, time and timezone, release types, flags, sources |
| [`artists.json`](artists.json) | Artist directory: names, aliases, groups/members, genres, flags |
| [`report.md`](report.md) | Notes from the latest build: source disagreements, newly seen artists |
| [`schema/`](schema/) | JSON Schemas for both files |

Updated every Monday at 03:00 KST by an automated build. The app reads:

```
https://raw.githubusercontent.com/Yashvanth1114/comeback-calendar-feed/main/releases.json
https://raw.githubusercontent.com/Yashvanth1114/comeback-calendar-feed/main/artists.json
```

## Where the data comes from

Release facts (artist, title, date, time, type) are collected from public schedule pages and linked back on every entry:

- [kpopcomebacks.com](https://www.kpopcomebacks.com/): release dates and exact times
- [kprofiles.com](https://kprofiles.com/): monthly comeback lists
- [K-pop Wiki](https://kpop.fandom.com/) on Fandom: artist names and group membership (wiki content is licensed [CC BY-SA](https://www.fandom.com/licensing))

The build obeys each site's robots.txt, waits between requests, identifies itself, and stops if a site blocks automated access. Only facts and source links are stored; no articles, images or descriptions are copied.

**Site owners:** to have your site removed, open an issue in this repository and it will be switched off.

Release information can change without notice. Check the linked sources for the latest details.
