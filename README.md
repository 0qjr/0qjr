### Kms

I build small, self-contained developer tools. Python and JavaScript, few dependencies, no framework when the platform is enough.

[![hookperch showing four received requests and the formatted JSON of one of them](https://raw.githubusercontent.com/0qjr/hookperch/main/docs/requests.png)](https://github.com/0qjr/hookperch)

| Project | What it does | Under the hood |
|---|---|---|
| [hookperch](https://github.com/0qjr/hookperch) | Temporary URL that shows incoming webhooks live | Flask, SQLite and Server Sent Events, with separate secrets to send and to read |
| [outagebell](https://github.com/0qjr/outagebell) | Uptime and SSL monitor with Discord alerts | One process, one alert per incident, even after a restart |
| [leakhalt](https://github.com/0qjr/leakhalt) | Pre-commit hook that blocks leaked keys and tokens | Scans the git index instead of the disk, zero dependencies, no network |
| [styleloupe](https://github.com/0qjr/styleloupe) | Chrome extension that reads the fonts, colors and contrast of a page | Manifest V3, Shadow DOM, no build step, no permanent access to sites |
| [pixfeather](https://github.com/0qjr/pixfeather) | Folder of images to WebP or AVIF | Parallel conversion, metadata removed, originals never changed |
| [factreadme](https://github.com/0qjr/factreadme) | Starter README, and a check that finds outdated ones | Static analysis only, never runs the project |

Every project has tests that run on each push, and a README that lists its known limits.

Found a bug or a case I missed? Open an issue.
