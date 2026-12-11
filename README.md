# releases

Runs [release-please](https://github.com/googleapis/release-please) for every Axolotl Cloud repository listed in [`repos.yaml`](repos.yaml).

Release credentials live only here. App repositories don't hold a token that can write releases or tags. They can only ask this repository to run release-please for them.

## How it works

1. A push to `main` in an app repository runs a job that calls the shared workflow [`axolotlcloud/workflows/.github/workflows/request-release.yaml`](https://github.com/axolotlcloud/workflows/blob/main/.github/workflows/request-release.yaml).
2. That workflow mints a token from the `axolotl-release-trigger` app, scoped to this repository, and sends a `repository_dispatch` event (`event_type: release-please`, `client_payload: {"repo": "<owner>/<name>"}`) here.
3. [`release.yaml`](.github/workflows/release.yaml) checks the requested repository against `repos.yaml` and rejects anything not listed. A schedule (hourly) or a manual run without a `repo` input covers every listed repository instead.
4. For each repository, a job in the `release` environment mints a token from the `axolotl-release` app, scoped to that one repository with `contents: write` and `pull-requests: write`. It then runs release-please against it with `repo-url`. release-please reads the repository's own `release-please-config.json` and `.release-please-manifest.json` from its default branch.
5. release-please opens or updates the release pull request. Once that pull request is merged, the next run creates the release:
   - Repositories that attach assets to their releases (jita) set `"draft": true` and `"force-tag-creation": true`. release-please creates the `vX.Y.Z` tag and then a draft release for it. The tag push, made with an app token rather than a `GITHUB_TOKEN`, runs the repository's own release workflow, which builds from the tag's commit, attaches the assets, and publishes the draft. These repositories have immutable releases, so assets can only be attached while the release is a draft.
   - Other repositories (`axolotlcloud/workflows`) get a published release and its tag directly.
6. After release-please, the job fails if the repository has a draft release that release-please created more than two hours earlier, or a draft whose tag doesn't exist. Only that repository's job fails, but it fails on every run, including the hourly schedule, until the draft is published. release-please's "Created releases" comment on the release pull request dates each draft; a draft without that comment is dated by its commit's date. Drafts in these repositories are reserved for release-please, so a draft made by hand fails the check too.

To recover, re-run the repository's failed release workflow, or run it manually with the tag if it never started. Don't delete the draft: the release pull request is already marked `autorelease: tagged` and the tag stays, so release-please won't create the release again.

Runs for the same repository never overlap; a newer request waits for the running one.

## Adding a repository

1. In the repository, add `release-please-config.json` and `.release-please-manifest.json` at the root of the default branch. If the repository attaches assets to its releases, set `"draft": true` and `"force-tag-creation": true` in the config, and add a release workflow that runs on `push` of `v*` tags, builds from the tag's full commit SHA, attaches the assets to the draft release, checks them, and publishes it with `gh release edit <tag> --draft=false` (see jita's `release.yaml`). Without `force-tag-creation`, the tag wouldn't exist until the draft is published, so the workflow wouldn't run and release-please couldn't find the previous release.
2. Add a job that calls `request-release.yaml` on pushes to `main`, pinned by full commit SHA with the release tag as a comment, and pass it the trigger app's key:

   ```yaml
   request-release:
     name: Request release
     if: github.event_name == 'push' && github.ref == 'refs/heads/main'
     permissions: {}
     uses: axolotlcloud/workflows/.github/workflows/request-release.yaml@<full commit SHA> # vX.Y.Z
     secrets:
       RELEASE_TRIGGER_APP_PRIVATE_KEY: ${{ secrets.RELEASE_TRIGGER_APP_PRIVATE_KEY }}
   ```

3. Install the `axolotl-release` app on the repository, and add it as a bypass actor on the repository's `release-tags` ruleset so it can create release tags.
4. Give the repository access to the org variable `RELEASE_TRIGGER_APP_CLIENT_ID` and the org secret `RELEASE_TRIGGER_APP_PRIVATE_KEY`, if their visibility is limited to selected repositories.
5. Add the repository to `repos.yaml` here.

## Admin setup

### GitHub Apps

| App | Repository permissions | Installed on | Credentials |
| --- | --- | --- | --- |
| `axolotl-release` | Contents: write, Pull requests: write | Every released repository | `RELEASE_APP_CLIENT_ID` variable and `RELEASE_APP_PRIVATE_KEY` secret in this repository's `release` environment only |
| `axolotl-release-trigger` | Contents: write (needed to send `repository_dispatch`) | `axolotlcloud/releases` only | Org variable `RELEASE_TRIGGER_APP_CLIENT_ID` and org secret `RELEASE_TRIGGER_APP_PRIVATE_KEY` |

Neither app needs webhooks.

### This repository

- Create a `release` environment limited to the `main` branch, holding the `axolotl-release` app's client ID and private key.
- Set the default workflow permissions to read-only (Settings → Actions → General → Workflow permissions).
- Add rulesets:
  - `main`: require a pull request and the `Lint workflows` check, and block force pushes and deletion.
  - Tag creation: block creating any tag except for repository admins. Branch creation stays open for Dependabot and agent pull requests; the environment's `main` limit keeps the `axolotl-release` key away from other branches.

`repository_dispatch` and `schedule` always run on the default branch, and the environment's branch limit keeps `workflow_dispatch` runs from other branches away from the `axolotl-release` key.

## License

Apache License 2.0. See [LICENSE](LICENSE).
