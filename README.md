# .github

README template, default community health files and shared workflows for `zyx1121` projects.

## README

Every project uses [templates/README.md](templates/README.md) in English, with [README.zh-TW.md](templates/README.zh-TW.md) and [README.zh-CN.md](templates/README.zh-CN.md) next to it. [templates/blocks.md](templates/blocks.md) holds the parts that change by project type: service, mcp, plugin, web, app, cli and research.

The page has two readers, so it has two halves:

| Part | Reader | Sections |
|------|--------|----------|
| Header | both | name, one line, badges, language switch |
| Human half | people who browse GitHub | demo, a two-sentence pitch, Features, Quick start, Usage, Configuration, How it works |
| Agent half | coding agents and LLM tools | For AI agents (a fixed list of labeled facts), Development, License |

### Content

- Each section answers one question. Delete a section that has nothing to say.
- The line under the name says what the project is and what you get, in 15 words or fewer.
- Features: 3 to 5 bullets. Each starts with a bold verb.
- Quick start is copy-paste, works in less than a minute, and ends with what you should see.
- Show the real thing: a screenshot, a GIF or real terminal output. Never show a mockup.
- No table of contents, Contributing boilerplate, acknowledgments or star-history charts. [CONTRIBUTING.md](CONTRIBUTING.md) in this repo covers every project.

### Sentences

The English follows [ASD-STE100](https://www.asd-ste100.org/) (Simplified Technical English), as adapted for agent-facing text by [asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill). A non-native reader or an agent must get one meaning from each sentence.

- One instruction per sentence. Instructions: 20 words or fewer. Descriptions: 25 words or fewer.
- Active voice and simple tenses: `hum sends`, not `is sent` or `has been sent`.
- Use the verb, not a noun made from it: `analyze`, not `perform an analysis of`.
- No phrasal verbs: `start`, not `spin up`. `use instead`, not `fall back to`.
- One name for one thing. Do not rotate synonyms.
- Numbers instead of adjectives: `7 MB`, not `tiny`. No `simple`, `fast`, `powerful`, `seamless` or `modern`.
- No semicolons, em dashes or middle dots (`·`). Write two sentences, or use a comma, a colon or parentheses.
- Paragraphs: one topic, 6 sentences or fewer. Use a list for steps and options.

Check a README before you commit it:

```sh
python3 scripts/ste-lint.py README.md
```

The Chinese translations keep the same rules where they apply: short sentences, one meaning each, and no em dashes or middle dots.

### The agent half

- The list keeps the labels and their order from the template. An agent then finds the same fact in the same place in every repo. Write `none` instead of deleting a label.
- `verify` is a command whose output proves the project works. It is not a description.
- `secrets` says what is secret and where it lives. It never contains a value.
- The rules for changing the code (where to build and test, conventions, traps) go in the repo's `AGENTS.md`.

### Header, badges, translations

- Badges: 4 or fewer, `style=flat-square`, and every badge must resolve. Dynamic shields badges do not work on private repos, so a private repo has no badges.
- Translations cover the human half. The agent half stays in English, and each translation links to it. Line 1 of a translation records the `README.md` commit that it translates, so a stale translation is easy to find.
- Header: a centered `<h1>` with the repo name. No banner image and no ASCII-art title.

## Repo settings and About

Every repo uses the same settings. Apply them when you create a repo:

```sh
gh repo create zyx1121/{repo} --public --description "{the README one line}"
gh api -X PATCH repos/zyx1121/{repo} -F allow_squash_merge=true -F allow_merge_commit=false \
  -F allow_rebase_merge=false -F delete_branch_on_merge=true -F has_wiki=false -F has_projects=false
```

- Merge: squash only, and GitHub deletes the branch after the merge.
- Wiki and Projects: off. Turn Projects on only for a repo that has a linked project board.
- Description: the one line from the README, in English, with no em dash or middle dot.
- Website: a live site only. Leave it empty when there is none, and do not point it at the Releases page.
- Topics: 3 to 5 lowercase words. Use one type word (`self-hosted`, `claude-code-plugin`, `mcp`, `website`, `macos-app`, `cli`, `research`, `course-project`), then the main technology and the domain.
- License: MIT for every public repo.

## Sign-in

A service that signs members in through WinLab Keycloak (auth.winlab.tw) follows the WinLab sign-in standard, on the lab wiki at `infra/sign-in`:

1. Keep a session 30 days without use, renewed once a day of use; at most 90 days, or no cap.
2. Keep sessions across a deploy: store them in the database or seal them with a key from the environment.
3. After sign-in, return the member to the page they opened, query included, through a `next` that only accepts paths on the site.
4. End access within 5 minutes of Keycloak disabling the account.
5. Sign out of Keycloak too (RP-initiated logout), and set the cookie `__Host-` or `__Secure-`, HttpOnly, Secure, `SameSite=Lax`.

A Next.js site starts from the skeleton of NYCU-WinLab/portal, tts and meet (`lib/auth/`, `proxy.ts`). Add the site to `keycloak/sign-in/sites.json` in NYCU-WinLab/pki: kilo checks every listed site against the standard each night.

## Health files

Defaults for every `zyx1121` repo that does not have its own:

| File | Covers |
|------|--------|
| [CONTRIBUTING.md](CONTRIBUTING.md) | How changes get proposed and merged |
| [SECURITY.md](SECURITY.md) | How to report a vulnerability |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Ground rules |
| [.github/ISSUE_TEMPLATE/](.github/ISSUE_TEMPLATE/), [PULL_REQUEST_TEMPLATE.md](PULL_REQUEST_TEMPLATE.md) | Issue forms and the PR template |

## Shared workflows

| Workflow | Does |
|------|--------|
| [alint.yml](.github/workflows/alint.yml) | Fails a pull request whose added lines break an alint grep rule, or a model rule when the repo has the `ANTHROPIC_API_KEY` secret ([zyx1121/plugin](https://github.com/zyx1121/plugin) `skills/alint`) |
| [image.yml](.github/workflows/image.yml) | Builds a repo's images once per commit with a registry cache, runs its smoke test, and pushes each as `candidate-<tree>`. On push it also uploads the pushed digests as an `image-digests-*` artifact |
| [built.yml](.github/workflows/built.yml) | Always says `hit=false`, because a registry tag cannot prove that ci passed. It stays so callers need no change |
| [passed.yml](.github/workflows/passed.yml) | The same for a repo whose ci builds no image: a pull request whose checks all passed writes down its files, and the push to main looks for them. A fork's run never counts |
| [promote.yml](.github/workflows/promote.yml) | On push and merge_group only, tags the digests of its run `tree-<tree>` after every check passed. The tag is informational |
| [ship.yml](.github/workflows/ship.yml) | On push to main, waits for ci on main to pass the commit, retags the digests from its `image-digests-*` artifacts `sha-<commit>` and `main`, then deploys them. It never builds |

A repo calls it with one file:

```yaml
# .github/workflows/alint.yml
name: alint
on:
  pull_request:
jobs:
  alint:
    uses: zyx1121/.github/.github/workflows/alint.yml@main
    # Pass the key by name: `secrets: inherit` does not cross accounts, so an
    # org repo calling this zyx1121 workflow would get nothing.
    secrets:
      ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
    # with:
    #   runs-on: '["self-hosted","carrel"]'
    #   container: node:22
```

### Deploy a service

A service ships only images that ci on main built and passed. The pull request builds and tests the same files first, and the merge builds them again from the registry cache. The tag `tree-<git tree>` names the files, not the commit. A pull request checks out its merge with main, so its tree is the tree the squash merge has.

1. `deploy/smoke.sh` starts the stack from the `<name>:ci` images and probes it.
2. `deploy/carrel-start.sh` reads `VERSION` (`sha-<commit>`), installs `compose.yaml` and starts the stack. It reports ready when web is healthy. The release also has `DIGESTS`, one `<name>@<digest>` per line. Pull those, because a branch can push a `sha-` tag too.
3. `compose.yaml` runs web with `init: true`, `stop_grace_period: 3s`, and a healthcheck with `start_interval: 1s`.
   A service that must not drop a request in a deploy runs in 2 slots behind a Caddy that holds the port. Copy `compose.yaml` and `deploy/carrel-start.sh` from [portal](https://github.com/NYCU-WinLab/portal). Its slots use `stop_grace_period: 60s`, so open requests finish. Both versions run together for up to a minute. A migration must keep the version before it working.
4. The app reads its commit at run time (for example from `VERSION` in `.env`), not at build time. The image is built before the merge commit exists.
5. A build that needs a secret reads it with `RUN --mount=type=secret,id=NAME,env=NAME`. The image job passes it under `secrets: build-env:` as a JSON object, each value written with `toJSON` so a multi-line value survives: `{"NAME": ${{ toJSON(secrets.NAME) }}}`. `secrets: inherit` does not cross organizations. Its value never lands in a layer, but what the build writes with it does, and `buildcache` keeps every stage: delete such files (for example `.next/cache`) in the same `RUN`. Forks and Dependabot build without secrets.
6. ship reports `deploy.started`, then `deploy.live` or `deploy.failed`, to golem. Wait for a deploy with `golem-watch <owner/repo> <sha>` (in the golem repo): it exits 0 when the commit is live and 1 when it fails.
7. A service on our own machines (enderchest, VM 117) uses `target: land` with `tenant: <machine>`. Link it on land first (zyx1121/land README).
8. A host without Docker (a Bun app in an LXC) ships a bundle: `deploy/release.Dockerfile` builds `FROM scratch` with the files under `/release`, image.yml builds it in the pull request like any image, and ship gets `bundle: <that image>`. The start script then runs the files in place, for example `exec bun build/server.js`.
9. A Carrel service (an image that runs only while it has requests) uses `target: service`, with `app: <service name>`. Deploy it once with `service_deploy` and link the repo with `service_update` (its `link` part) first. It needs no `deploy/carrel-start.sh` and no `compose.yaml`.

A tag proves nothing, because any branch of the repo can push an image with any tag. So ship.yml deploys a digest, not a tag. It reads the digest from the `image-digests-*` artifacts of the push run of ci on main, which a pull request cannot write. Pin every `uses: zyx1121/.github/...` line to a full commit SHA instead of `@main`, so a pull request cannot change these workflows. The examples below say `@main` to stay short. Use the SHA of the latest commit of this repo.

```yaml
# .github/workflows/ci.yml
name: ci
on:
  pull_request:
  push:
    branches: [main]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      # the repo's own lint, typecheck and tests
  image:
    uses: zyx1121/.github/.github/workflows/image.yml@main
    permissions:
      contents: read
      packages: write
    with:
      images: '[{"name": "ghcr.io/<owner>/<repo>"}]'
      smoke: bash deploy/smoke.sh
  promote:
    needs: [check, image]
    uses: zyx1121/.github/.github/workflows/promote.yml@main
    permissions:
      contents: read
      packages: write
    with:
      images: '["ghcr.io/<owner>/<repo>"]'
```

#### Make ci shorter

These steps took the ci of Portal's pull requests from a p50 of 233 s (n=20) to 149 s (n=11). Measure each job before and after.

1. The `built` job below now always says `hit=false`, so the push to main builds and tests again. ship deploys only what that run built. Keep the conditions: a skipped job skips every job after it, so `promote` must name the results it needs.
2. Build once. The image job builds the app, so `check` does not. When `check` runs the typecheck, turn it off in the image build.
3. Run the checks of one job at the same time (`bun run --parallel`), and put tests that need a database in their own job.
4. Keep the default `cache: min` of image.yml when the install step is quick. With `max`, the build downloads and unpacks `node_modules`, which takes longer than `bun install`. The p50 of the Build step (n=6) fell from 62 s to 43 s in zyx-tw/ui. It fell from 86 s to 70 s in meet. Set `max` when a stage before the last one compiles for minutes.
5. Split a `check` that takes longer than `image` into jobs. The slowest job sets the time of ci, so a shorter `check` changes nothing when `image` is slower.

```yaml
# .github/workflows/ci.yml, the changed parts
jobs:
  built:
    if: github.event_name == 'push'
    uses: zyx1121/.github/.github/workflows/built.yml@main
    permissions:
      contents: read
      packages: read
    with:
      images: '["ghcr.io/<owner>/<repo>"]'
  check: # the same two lines on image
    needs: built
    if: ${{ !cancelled() && needs.built.outputs.hit != 'true' }}
  promote:
    needs: [check, image]
    if: ${{ !cancelled() && needs.check.result == 'success' && needs.image.result == 'success' }}
```

```yaml
# .github/workflows/release.yml
name: release
on:
  push:
    branches: [main]
jobs:
  ship:
    uses: zyx1121/.github/.github/workflows/ship.yml@main
    permissions:
      contents: read
      packages: write
      actions: read
      id-token: write
    with:
      images: '["ghcr.io/<owner>/<repo>"]'
      tenant: <carrel tenant>
      app: <carrel app>
```

A repo whose ci builds no image uses passed.yml in place of built.yml. A check that runs on main only keeps its own `if`, without the hit. `mark` names each check it needs: `contains(needs.*.result, 'skipped')` was true on a pull request, where `passed` is skipped, and nothing was written down.

```yaml
# .github/workflows/ci.yml, the changed parts
jobs:
  passed:
    if: github.event_name == 'push'
    uses: zyx1121/.github/.github/workflows/passed.yml@main
    permissions:
      contents: read
      actions: read
  check: # the same two lines on every job the pull request ran
    needs: passed
    if: ${{ !cancelled() && needs.passed.outputs.hit != 'true' }}
  mark:
    needs: [check] # every check
    if: ${{ !cancelled() && github.event_name != 'push' && needs.check.result == 'success' }}
    uses: zyx1121/.github/.github/workflows/passed.yml@main
    permissions:
      contents: read
      actions: read
    with:
      mark: true
```
