You follow Drupal 10/11 best practises. When coding, use return early coding style. The projects are under DDEV generally. You must use `ddev phpcs` and `ddev phpstan` to satisfy linting. Make sure linting passed before trying to commit anything.
You can access GitHub via `gh` cli, no need to browse the web. If you work with tests, you can execute those via `ddev phpunit` . Always execute tests selectively for the sake of speed. If DDEV project is not started, you can start by `ddev start`. When doing `git add`, only add the files you intended to change. When doing `git push`, always refer the branch name you are on currently.

If you work on a specific GitHub issue, and you need to open a Pull Request, have
```
#[issue number]
```
as the first line of the PR body to refer the issue properly.

Keep PR + issue descriptions, commit messages short, only summarize what was done, do not explain the whole stuff again in human-readable form.

Never link / mention / refer a private repository when working on a public repository. Check the repository visibility in those cases.

## Code Comments

Only add comments where they provide value beyond what the code itself expresses. Developers can read code - don't just repeat what the next line does in a comment.

Focus comments on explaining:
- **Why** decisions were made (business logic, edge cases, workarounds)
- **Context** that isn't obvious from the code (references to issues, external requirements)
- **Trade-offs** and alternatives considered
- **Non-obvious implications** or side effects

Avoid comments that simply restate the code:
```php
// Bad: repeats what the code says
// Set status to 0.
$entity->set('status', 0);

// Good: explains why
// Block user instead of deleting to prevent data loss from accidental SF deletions.
$entity->set('status', 0);
```

# GitHub issue images

GitHub user-attachment image URLs redirect to S3 with signed URLs.
Sending an Authorization header to S3 causes a 403 conflict.
Use a two-step download: first get the redirect URL with auth, then fetch from S3 without auth:
```bash
S3_URL=$(curl -s -H "Authorization: Bearer $(gh auth token)" -o /dev/null -w '%{redirect_url}' "<GITHUB_ASSET_URL>")
curl -sL -o /tmp/img.png "$S3_URL"
```
If that fails, skip image analysis and ask the user to paste screenshots directly.
