# GitHub Issues — list open issues from a public repository

## Metadata

- **Format version** `0.1`
- **Service** GitHub REST API
- **Environment** Public read-only API with `octocat/Spoon-Knife` as a test repository
- **API version** `2026-03-10`

## Applicability

> Add a command that lists up to ten of the newest open issues in a public GitHub repository. Show the issue number, title, and link.

Use this recipe for public repositories and an interactive read-only command. Private repositories and editing issues require separate authorization and workflows.

## Prerequisites

- This public endpoint can be called without a token. Network access to `https://api.github.com` is required. Unauthenticated calls share an IP-based rate limit.
- Use `octocat/Spoon-Knife` for a smoke test. Repository contents can change, so use fixtures for stable assertions about pagination and filtering.

## Implementation

1. Adapt the command to the app's existing entry point and HTTP client. Accept an `owner/repo` argument and encode each segment before constructing the request.
2. Call `GET /repos/{owner}/{repo}/issues?state=open&sort=created&direction=desc&per_page=30` with `Accept: application/vnd.github+json` and `X-GitHub-Api-Version: 2026-03-10`. Follow the client's normal User-Agent convention and set a request timeout.
3. Skip entries with a `pull_request` key. Follow the response's `Link` header when it contains a `rel="next"` URL on `https://api.github.com` and more issues are needed. Stop at ten qualifying issues or when there is no next page. Present the `number`, `title`, and `html_url` in response order.
4. Distinguish an empty result from a `404` for an unavailable repository. When GitHub indicates rate limiting, honor any retry guidance and surface the error to the caller. Avoid an immediate retry loop.

## Verification

Run the command against `octocat/Spoon-Knife`. Use this direct API call to confirm service connectivity and inspect the first page:

```sh
curl --fail-with-body --silent --show-error --max-time 15 \
  --header 'Accept: application/vnd.github+json' \
  --header 'X-GitHub-Api-Version: 2026-03-10' \
  'https://api.github.com/repos/octocat/Spoon-Knife/issues?state=open&sort=created&direction=desc&per_page=30'
```

| Check | Action | Expected evidence |
| --- | --- | --- |
| End to end | Run the app command against the public test repository. | A successful read with up to ten entries. Every entry is an open issue with a number, title, and GitHub URL. No pull requests appear. |
| Pagination | Use two fixture pages. Give the first page a next link and fewer than ten qualifying issues after filtering. | The command follows the next link, keeps order, filters pull requests, and stops once it has ten results. |
| Error handling | Exercise a fixture returning `404` and a rate-limit fixture. | The command reports the correct error instead of showing an empty issue list. It does not immediately retry a rate-limited request. |

If network access is unavailable, report the public API check as blocked even if the fixtures pass.

## References

- [List repository issues](https://docs.github.com/en/rest/issues/issues?apiVersion=2026-03-10#list-repository-issues)
- [REST API versions](https://docs.github.com/en/rest/about-the-rest-api/api-versions)
- [REST API pagination](https://docs.github.com/en/rest/using-the-rest-api/using-pagination-in-the-rest-api)
- [REST API rate limits](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)
