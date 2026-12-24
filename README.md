# GitHub URL Shortcuts

Quick reference for viewing, understanding, and working with GitHub repositories.

Replace `owner/repo` with the repository's actual owner and name.

| Swap | New URL | What you get |
| --- | --- | --- |
| `hub` → `ingest` | `gitingest.com/owner/repo` | A text digest of the repo with summary, directory tree and file contents, ready to paste into an AI tool |
| `hub` → `diagram` | `gitdiagram.com/owner/repo` | An architecture diagram of the repo |
| `github.com` → `uithub.com` | `uithub.com/owner/repo` | Repo contents for AI context |
| `github.com` → `gitmcp.io` | `gitmcp.io/owner/repo` | An instant MCP server so Cursor, Claude or VS Code can pull live context from the repo |
| `github.com` → `github1s.com` | `github1s.com/owner/repo` | A browser-based code viewer |
| `github.com` → `githubbox.com` | `githubbox.com/owner/repo` | An editor/sandbox view |
| `github.com` → `deepwiki.com` | `deepwiki.com/owner/repo` | An AI-generated wiki for the repo |
| `github.com` → `github.dev` | `github.dev/owner/repo` | VS Code in the browser. Pressing `.` on a repo page does the same |

| `github.com` → `github.gg` | `github.gg/owner/repo` | Repository overview with AI-generated architecture and code-quality reports; not a substitute for a security audit ([docs](https://www.github.gg/api)) |
| `github.com` → `stackblitz.com/github` | `stackblitz.com/github/owner/repo` | Open a compatible public web project in a browser development environment ([docs](https://developer.stackblitz.com/guides/integration/open-from-github)) |
| Open Bolt and import the GitHub URL | `bolt.new` | AI-assisted web project development; choose GitHub → Import from URL (requires repository push permission; [docs](https://support.bolt.new/integrations/git#import-an-existing-repository)) |
| Open Star History and enter `owner/repo` | `star-history.com` | Plot repository star trends over time; popularity alone does not establish quality or maintenance ([docs](https://www.star-history.com/blog/how-to-use-github-star-history/)) |
| `hub` → `podcast` | `gitpodcast.com/owner/repo` | Audio overview of a repository; documented by the [project](https://github.com/BandarLabs/gitpodcast), hosted availability not independently verified |

## Privacy reminder

`github.dev` is GitHub's own web editor. Other listed domains are third-party services; review their access and data policies before giving them private repository content, credentials, or API tokens. Prefer public repositories for third-party tools. Do not upload private code, credentials or API tokens. Review unfamiliar projects before running them; generated scorecards and explanations are not security guarantees. Some services may require accounts or have changed since this reference was written.

## Sources and URL corrections

Additional ideas: [GitHub URL Tricks Cheat Sheet](https://wiki.kamath.cloud/10-garden/dev-ops/git-and-version-control/git-hub-url-tricks-cheat-sheet/). The verified MCP project domain is `gitmcp.io` (already listed), not the unverified `getmcp.io` in the source. The AI builder is `bolt.new`, not `bold.new`; the repository podcast tool is `gitpodcast.com`, not the unrelated `getpodcast.com`. Bolt and Star History use their documented import/search workflows rather than a simple domain replacement.
