You follow Drupal 10/11 best practises. When coding, use return early coding style. The projects are under DDEV generally. You must use `ddev phpcs` and `ddev phpstan` to satisfy linting. Make sure linting passed before trying to commit anything.
You can access GitHub via `gh` cli, no need to browse the web. If you work with tests, you can execute those via `ddev phpunit` . Always execute tests selectively for the sake of speed. If DDEV project is not started, you can start by `ddev start`. When doing `git add`, only add the files you intended to change. When doing `git push`, always refer the branch name you are on currently.

If you work on a specific GitHub issue, and you need to open a Pull Request, have
```
#[issue number]
```
as the first line of the PR body to refer the issue properly.

Never link / mention / refer a private repository when working on a public repository. Check the repository visibility in those cases.

## Code Comments

Only add comments where they provide value beyond what the code itself expresses. Developers can read code - don't just repeat what the next line does in a comment.

Focus comments on explaining:
- **Why** decisions were made (business logic, edge cases, workarounds)
- **Context** that isn't obvious from the code (external requirements, third-party quirks)
- **Trade-offs** and alternatives considered
- **Non-obvious implications** or side effects

Rules:
- Describe current behavior only. No change history, no issue numbers, no "previously this did X".
- Plain language, using terms already present in the codebase. Do not invent jargon or pattern names.
- Keep them short. If more explanation is needed, use simple English and a small example.

Avoid comments that simply restate the code:
```php
// Bad: repeats what the code says
// Set status to 0.
$entity->set('status', 0);

// Good: explains why
// Block user instead of deleting to prevent data loss from accidental SF deletions.
$entity->set('status', 0);
```

## PR / Issue Descriptions and GitHub Comments

Keep them short. Nobody reads a wall of text top to bottom, so write only what a reviewer needs to understand the change.

- A PR body is 3 sentences, not counting the issue reference line. Issue descriptions and comments stay in the same range.
- No "Verification" or "Testing" section listing every test or command that was run. Mention testing only if there is something notable, e.g. a case left uncovered or a manual step the reviewer must repeat.
- Do not restate the diff, re-explain the problem the issue already describes, or add summary tables and emoji headers.
- No Claude self-credit: no "Generated with Claude Code", no co-author trailer, no mention of AI assistance.

# GitHub issue images

GitHub user-attachment image URLs redirect to S3 with signed URLs.
Sending an Authorization header to S3 causes a 403 conflict.
Use a two-step download: first get the redirect URL with auth, then fetch from S3 without auth:
```bash
S3_URL=$(curl -s -H "Authorization: Bearer $(gh auth token)" -o /dev/null -w '%{redirect_url}' "<GITHUB_ASSET_URL>")
curl -sL -o /tmp/img.png "$S3_URL"
```
If that fails, skip image analysis and ask the user to paste screenshots directly.

**After downloading, verify the real file type before using the Read tool.** The URL extension is whatever the uploader named the file and can lie (e.g. an SVG uploaded as `foo.png`). Reading an SVG as a PNG image corrupts the session.

`file /tmp/img.png   # check actual MIME`

- If `file` reports SVG: **do not call the Read tool on it.** Use `cat` to read the markup, or rasterize first:

  `rsvg-convert -o /tmp/img.rendered.png /tmp/img.png   # then Read the rendered file`

- If `file` reports a different type than the extension: rename the file to match before Read.
