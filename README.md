# opensourced

I'm Sai Sinare ([@Saisinare](https://github.com/Saisinare)), and this is the log of my open source journey: what I worked on, where it went, and what happened to it.

I mostly work in React and TypeScript, and in Python when the project is about AI systems.

**So far:** 6 pull requests merged across 5 projects, 2 waiting for review. _Last updated 1 January 2027._

## Merged

| Merged | Project | What I did | PR |
| --- | --- | --- | --- |
| 18 Dec 2026 | [Voiden](https://github.com/VoidenHQ/voiden) | Export API requests to an OpenAPI 3.1 spec from the command line | [#686](https://github.com/VoidenHQ/voiden/pull/686) |
| 13 Dec 2026 | [ChunkHound](https://github.com/chunkhound/chunkhound) | Find the existing index when `--db` points at its parent folder | [#625](https://github.com/chunkhound/chunkhound/pull/625) |
| 17 Nov 2026 | [Tracekit](https://github.com/Cygnux-Labs/Tracekit) | Show when a blocked or unanswered tool call ran anyway | [#691](https://github.com/Cygnux-Labs/Tracekit/pull/691) |
| 11 Nov 2026 | [ChunkHound](https://github.com/chunkhound/chunkhound) | Make similar-code search respect the path filter on LanceDB | [#496](https://github.com/chunkhound/chunkhound/pull/496) |
| 10 Nov 2026 | [React95](https://github.com/React95/React95) | Keyboard navigation for menus and submenus | [#600](https://github.com/React95/React95/pull/600) |
| 8 Nov 2026 | [Community Platform](https://github.com/ONEARMY/community-platform) | Admin page that lists every project | [#5019](https://github.com/ONEARMY/community-platform/pull/5019) |

## Waiting for review

| Opened | Project | What I did | PR |
| --- | --- | --- | --- |
| 5 Dec 2026 | [Wigolo](https://github.com/KnockOutEZ/wigolo) | Stop overdue watch runs and webhook deliveries when the server stops | [#914](https://github.com/KnockOutEZ/wigolo/pull/914) |
| 20 Oct 2026 | [RocketRide](https://github.com/rocketride-org/rocketride-server) | Send the same Bedrock model id at save time and at run time | [#2729](https://github.com/rocketride-org/rocketride-server/pull/2729) |

## Notes on the merged work

### Voiden: OpenAPI export

Voiden keeps API requests in Markdown files. I added a `voiden-runner export openapi` command that turns those files into an OpenAPI 3.1 spec, as YAML or JSON. It shipped in version 2.5.1.

### ChunkHound: finding the index

Pointing `--db` at the folder above an index failed, because ChunkHound looked for a file that wasn't there. It now finds the index in both the current layout and the older single-file one.

### Tracekit: "blocked", but it ran

Tracekit records what coding agents do. A tool call could be denied and still run, yet the viewer said only "BLOCKED". It now says "BLOCKED · RAN ANYWAY", and does the same for requests nobody answered.

### ChunkHound: path filter

On LanceDB, a search for similar code ignored the path filter and returned results from outside the requested folder. The filter now runs before the search, so results from other folders can't use up the limit.

### React95: menus without a mouse

Submenus opened only on hover, so keyboard users couldn't reach them. Arrow keys, Home, End, Enter, Space and Esc now work, following the WAI-ARIA menu pattern.

### Community Platform: projects overview

Admins had no single place to see all projects. I added a page showing each one's author, category, status, and comment and view counts, with tests.

## What gets logged here

Every pull request I open on someone else's project goes in the tables above, including the ones that don't get merged. Each merged one gets a short note: what was wrong, and what changed.
