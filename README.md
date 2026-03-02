# GitHub Daily Activity Summary (GraphQL)

Reference commands to query commit activity for one user on one repository.

## 1) Prerequisites

- `curl`
- `jq`
- GitHub Personal Access Token in `GITHUB_TOKEN`
  - Public repo: `read:user` is usually enough.
  - Private repo: include `repo`.

## 2) Environment Variables

Required:

```bash
export GITHUB_TOKEN="ghp_xxx"
export GITHUB_LOGIN="franck-sorel"
export REPO_OWNER="YOUR_REPO_OWNER"
export REPO_NAME="YOUR_REPO_NAME"
```

Optional (safe defaults):

```bash
export BRANCH="${BRANCH:-refs/heads/main}"
export FIRST="${FIRST:-100}"
export GITHUB_API="${GITHUB_API:-https://api.github.com/graphql}"
```

## 3) Sub-Commands (Step by Step)

### Sub-command A: Validate tools and env

```bash
command -v curl >/dev/null || { echo "Missing dependency: curl"; exit 1; }
command -v jq >/dev/null || { echo "Missing dependency: jq"; exit 1; }

: "${GITHUB_TOKEN:?Set GITHUB_TOKEN}"
: "${GITHUB_LOGIN:?Set GITHUB_LOGIN}"
: "${REPO_OWNER:?Set REPO_OWNER}"
: "${REPO_NAME:?Set REPO_NAME}"
```

### Sub-command B: Resolve `USER_ID` from GitHub login

```bash
USER_ID="$(
  jq -n \
    --arg login "$GITHUB_LOGIN" \
    '{query:"query($login:String!){ user(login:$login){ id }}", variables:{login:$login}}' |
  curl -fsS -X POST "$GITHUB_API" \
    -H "Authorization: bearer $GITHUB_TOKEN" \
    -H "Content-Type: application/json" \
    --data-binary @- |
  jq -er '.data.user.id'
)"
```

### Sub-command C: Build GraphQL payload for commit history

```bash
PAYLOAD="$(
  jq -n \
    --arg owner "$REPO_OWNER" \
    --arg name "$REPO_NAME" \
    --arg branch "${BRANCH:-refs/heads/main}" \
    --argjson first "${FIRST:-100}" \
    --arg userID "$USER_ID" \
    '{
      query: "query($repoOwner: String!, $repoName: String!, $branch: String!, $first: Int!, $userID: ID!) {
        repository(owner: $repoOwner, name: $repoName) {
          ref(qualifiedName: $branch) {
            target {
              ... on Commit {
                history(first: $first, author: { id: $userID }) {
                  nodes {
                    committedDate
                    message
                    oid
                    author { name email user { login } }
                  }
                  pageInfo {
                    hasNextPage
                    endCursor
                  }
                }
              }
            }
          }
        }
      }",
      variables: {
        repoOwner: $owner,
        repoName: $name,
        branch: $branch,
        first: $first,
        userID: $userID
      }
    }'
)"
```

### Sub-command D: Execute query and print useful output

```bash
curl -fsS -X POST "$GITHUB_API" \
  -H "Authorization: bearer $GITHUB_TOKEN" \
  -H "Content-Type: application/json" \
  --data-binary "$PAYLOAD" |
jq -r '
  .data.repository.ref.target.history.nodes[]
  | "\(.committedDate)\t\(.oid[0:7])\t\(.message | split("\n")[0])"
'
```

## 4) Full Powerful Command (All-In-One, Hardened)

Use this as a direct reference command when you need fast, accurate results.

```bash
bash -ceu '
set -o pipefail

require_cmd() { command -v "$1" >/dev/null || { echo "Missing dependency: $1" >&2; exit 1; }; }
require_cmd curl
require_cmd jq

: "${GITHUB_TOKEN:?Set GITHUB_TOKEN}"
: "${GITHUB_LOGIN:?Set GITHUB_LOGIN}"
: "${REPO_OWNER:?Set REPO_OWNER}"
: "${REPO_NAME:?Set REPO_NAME}"

BRANCH="${BRANCH:-refs/heads/main}"
FIRST="${FIRST:-100}"
GITHUB_API="${GITHUB_API:-https://api.github.com/graphql}"

USER_ID="$(
  jq -n \
    --arg login "$GITHUB_LOGIN" \
    '"'"'{query:"query($login:String!){ user(login:$login){ id }}", variables:{login:$login}}'"'"' |
  curl -fsS -X POST "$GITHUB_API" \
    -H "Authorization: bearer $GITHUB_TOKEN" \
    -H "Content-Type: application/json" \
    --data-binary @- |
  jq -er ".data.user.id"
)"

jq -n \
  --arg owner "$REPO_OWNER" \
  --arg name "$REPO_NAME" \
  --arg branch "$BRANCH" \
  --argjson first "$FIRST" \
  --arg userID "$USER_ID" \
  '"'"'{
    query: "query($repoOwner: String!, $repoName: String!, $branch: String!, $first: Int!, $userID: ID!) {
      repository(owner: $repoOwner, name: $repoName) {
        ref(qualifiedName: $branch) {
          target {
            ... on Commit {
              history(first: $first, author: { id: $userID }) {
                nodes {
                  committedDate
                  message
                  oid
                  author { name email user { login } }
                }
                pageInfo { hasNextPage endCursor }
              }
            }
          }
        }
      }
    }",
    variables: {
      repoOwner: $owner,
      repoName: $name,
      branch: $branch,
      first: $first,
      userID: $userID
    }
  }'"'"' |
curl -fsS -X POST "$GITHUB_API" \
  -H "Authorization: bearer $GITHUB_TOKEN" \
  -H "Content-Type: application/json" \
  --data-binary @- |
jq -r '"'"'
  .data.repository.ref.target.history.nodes[]
  | "\(.committedDate)\t\(.oid[0:7])\t\(.message | split("\n")[0])"
'"'"'
'
```

## 5) Example Run

```bash
export GITHUB_TOKEN="ghp_xxx"
export GITHUB_LOGIN="franck-sorel"
export REPO_OWNER="franck-sorel"
export REPO_NAME="book-on-zep-pipeline"
export BRANCH="refs/heads/main"
export FIRST="50"
```

Then run the full command above.
