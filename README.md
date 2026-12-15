# jira-cli

A zero-dependency Jira Cloud CLI. Single Node.js script, no `npm install` required.

## Setup

Copy `jira.env.example` to `jira.env` (or `~/.config/jira/jira.env` for a global install) and fill in your credentials:

```
JIRA_API_TOKEN=your-api-token
JIRA_HOST=your-site.atlassian.net
JIRA_EMAIL=you@example.com
JIRA_PROJECT=ABC
```

Get an API token at [id.atlassian.com/manage-profile/security/api-tokens](https://id.atlassian.com/manage-profile/security/api-tokens).

## Usage

```
node jira.cjs <command> [args]

Commands:
  open       [--epic KEY] [--status name] [--priority name] [--assignee email]
  view       <KEY>
  create     "<summary>" [--epic KEY] [--priority name] [--issuetype name|id] [--desc "text"]
  close      <KEY> <comment>
  comment    <KEY> <comment>
  transition <KEY> <status-name>
  update     <KEY> [--priority p] [--assignee email] [--issuetype name]
  link       <KEY> <link-type> <TARGET-KEY>
```

## Config resolution

The script looks for config in this order:

1. `$JIRA_ENV_FILE` — explicit path override
2. `./jira.env` or `./.env` in the current working directory
3. `../.env` relative to the script (useful when the script lives in a subdirectory)
4. `~/.config/jira/jira.env` or `~/.jira.env`

## Examples

```sh
# List open tickets
node jira.cjs open

# Filter by epic and status
node jira.cjs open --epic PROJ-10 --status "In Progress"

# View a ticket with comments
node jira.cjs view PROJ-42

# Create a bug
node jira.cjs create "Login fails on Safari" --issuetype Bug --priority High

# Add a comment
node jira.cjs comment PROJ-42 "Reproduced on Safari 17.4"

# Move to a status
node jira.cjs transition PROJ-42 "In Progress"

# Close with a comment
node jira.cjs close PROJ-42 "Fixed in v1.2.3"

# Link two tickets. The command reads left to right, so each of these
# records "PROJ-42 is blocked by PROJ-38" (and "PROJ-38 blocks PROJ-42"):
node jira.cjs link PROJ-42 "is blocked by" PROJ-38
node jira.cjs link PROJ-38 blocks PROJ-42
```

`link A <link-type> B` means "A <link-type> B". The link type can be the
type's name (`Blocks`), its outward phrase (`blocks`) or its inward phrase
(`is blocked by`). The name and the outward phrase both read from A, so
`link A Blocks B` also means "A blocks B". For a type whose two phrases are
the same, such as `relates to`, the order does not matter. Run with an
unknown type to list the ones your site has.

# Further Reading

Read more about why I created this tool over on my blog:

[Holy Burning Tokens, Batman! or how Atlassian’s Rovio MCP eats tokens for breakfast.](https://automatica.com.au/2026/06/holy-burning-tokens-batman-or-how-atlassians-rovio-mcp-eats-tokens-for-breakfast/)
