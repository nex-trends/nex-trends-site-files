# NEX-ROUND hosted course list

## What this is
The /golf/<slug> demo pages on nex-trends.com load course configs from one public JSON file. The `src/data/courses/*.ts` files stay in the site as the fallback. Remote data wins field by field, and fields that only exist in a file are kept.

- Host: GitHub repo `nex-trends/nex-trends-site-files`. It's public and already holds robots.txt and sitemap.xml. Branch: `main`. Path: `nexround/courses.json`.
- URL (baked into the site as REMOTE_COURSES_URL):
  https://raw.githubusercontent.com/nex-trends/nex-trends-site-files/main/nexround/courses.json
- Local master copy: `hosted/courses.json`. The file has one course per line so diffs stay readable.
- Freshness: the site caches the file for 5 min per server instance, and raw.githubusercontent.com caches it for about 5 min. Plan on up to about 10 min before a change shows.
- Only public course data goes in this file. Never put secrets or tokens in it.

## Shape
`{ "version": 1, "updated": "YYYY-MM-DD", "note": "...", "courses": [GolfCourseConfig, ...] }`

Course fields: slug, name, shortName, assistantName ("Ask <shortName>", which also sets the page title "<assistantName> | <name>"), city, state, address, phone, tel (+1...), website, domain, par, yardsPublished, center [lng,lat], proTips[3], dataNote, theme {primary, accent, surface, ink}, holes[{n, par, yds, hdcp?, line:[[lng,lat],...] from tee to green}].

The site skips a course unless it has: non-empty slug, name, and shortName; numeric par and yardsPublished; and a center. Its holes array must be non-empty, and each hole needs numeric n, par, and yds plus a line of at least 2 points.

## Add a course
1. Build the config the same way as batch 3 (see `batch-3/fetch_batch3.py`, `fetch_holes3.py`, `build_batch3.py`, `themes_batch3.py`):
   - Get the OSM golf=hole ways and turn each into a tee-to-green line, with OSM-computed yards.
   - Take par, published yardage, and hdcp from the scorecard (grassy-scorecards.json style).
   - Take the address, phone, and website from the course site or Google Places.
   - Pull the theme colors from the course site.
2. Append the course as one line to `courses.courses` in hosted/courses.json and bump `updated`. The slug must be lowercase, hyphenated, and unique.
3. Validate locally:
   `node -e 'const d=JSON.parse(require("fs").readFileSync("hosted/courses.json"));const s=new Set();for(const c of d.courses){if(s.has(c.slug))throw c.slug;s.add(c.slug);if(!c.holes.every(h=>h.line.length>=2))throw c.slug}console.log(d.courses.length,"ok")'`
4. Commit `nexround/courses.json` to main of nex-trends/nex-trends-site-files. The cursor-github connector can't write files, so use one of these:
   - (a) a Grok Build cloud agent on that repo opens a PR with the new file, then Archer merges it with cursor-github mergePullRequest;
   - (b) Darrin uploads it in the GitHub web UI (Add file > Upload files, folder nexround/);
   - (c) gh CLI, if it's ever logged in on the box.
5. Check it's live:
   - `curl -s <URL> | node -e 'let s="";process.stdin.on("data",d=>s+=d).on("end",()=>console.log(JSON.parse(s).courses.length))'`
   - Wait about 10 min, then check that https://nex-trends.com/golf/<slug> has the raw HTML `<title>` "Ask <shortName> | <name>". The generic "Course demo | NEX-ROUND Interactive Demo" title means the site hasn't picked it up yet, or the course failed validation.
6. Mark it live in the NEX-ROUND catalog Page.

## Edit or remove a course
- Edit: change the course's line and commit. It shows within about 10 min.
- Remove a course that exists only in the JSON: delete its line and the page goes back to the generic fallback. A course that also has a .ts file falls back to that file's data.

## Roll back
- Bad data: revert the commit on GitHub (the History view, or a revert PR) or re-upload the previous file. The site keeps serving its last good copy if the file is broken or unreachable, and if a server restarts with no good copy it uses the .ts files.
- Turn remote loading off completely: in AI Studio, set REMOTE_COURSES_URL in src/data/remoteCourses.ts to "" (or have loadRemoteCourses return []). All pages fall back to the .ts files.

## Files
- courses.json: all 20 courses (1-20) with themes. Titles for courses 1-12 checked against the live site on 2026-12-14.
- ai-studio-paste-remote-courses-part-1.txt: the loader module and route loader.
- ai-studio-paste-remote-courses-part-2.txt: theme and assistant name, course lists, and checks.
- extract.js: rebuilds the course list from the old paste files (one-off).
