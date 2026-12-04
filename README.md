# Plugin translation workflows

## Transifex

### Push

This workflow will push the up-to-date locales sources to Transifex.

You can use this workflow using the following Github Actions configuration.

```yaml
name: "Update locales sources"

on:
  push:
    branches:
      - "main"

jobs:
  push-sources-on-transifex:
    name: "Push locales sources"
    uses: "glpi-project/plugin-translation-workflows/.github/workflows/transifex-push-sources.yml@v1"
    secrets:
      # The Transifex API token used to push sources.
      transifex-token: "${{ secrets.TRANSIFEX_TOKEN }}"
```


### Push / pull

This workflow will fetch the latest translations from Transifex and propose a pull request with the incoming changes.

You can use this workflow using the following Github Actions configuration.

```yaml
name: "Synchronize locales"

on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:

jobs:
  sync-with-transifex:
    name: "Sync with transifex"
    uses: "glpi-project/plugin-translation-workflows/.github/workflows/transifex-sync.yml@v1"
    with:
      bot-client-id: "${{ vars.GLPI_PROJECT_BOT_CLIENT_ID }}"
    secrets:
      bot-private-key: "${{ secrets.GLPI_PROJECT_BOT_PRIVATE_KEY }}"
      # The Transifex API token used to push sources and pull translations.
      transifex-token: "${{ secrets.TRANSIFEX_TOKEN }}"
```

A token other than the workflow `GITHUB_TOKEN` is required, otherwise the pull request would not trigger other workflows.
The workflow accepts, in this order of precedence:

1. `bot-token` secret: a token (PAT or GitHub App token) with the `Contents` and `Pull requests` read/write permissions, used as is.
2. `bot-client-id` input and `bot-private-key` secret. Used by a GitHub App with the `contents: write` and `pull-requests: write` permissions.

`github-token` is a deprecated alias of `bot-token`, used when `bot-token` is not set.


### Locales guard

This workflow closes, with an explanatory comment, any pull request that modifies translation files (`locales/*.po` or `locales/*.mo`), since they are overwritten by the next synchronization.
Pull requests from an `i18n-updates*` branch of the repository (those created by the push / pull workflow) are allowed, as are changes to the `.pot` source file.
Reopening a closed pull request closes it again: maintainers who must change translation files directly (e.g. dropping a language, also to be removed on Transifex) have to push from an `i18n-updates*` branch of the repository.
Repositories without a `.tx/config` file on the pull request base branch are not checked, so the same configuration can be deployed to every plugin.

You can use this workflow using the following Github Actions configuration.

```yaml
name: "Locales guard"

on:
  pull_request_target:
    types:
      - "opened"
      - "reopened"
      - "synchronize"

jobs:
  transifex-locales-guard:
    name: "Locales guard"
    permissions:
      contents: "read"
      pull-requests: "write"
    uses: "glpi-project/plugin-translation-workflows/.github/workflows/transifex-locales-guard.yml@v1"
    # Optional, URL of the plugin Transifex project linked in the closing comment; defaults to the project of `.tx/config`.
    # with:
    #   transifex-url: "https://app.transifex.com/teclib/glpi-project-plugin-metabase/"
```

The workflow must be triggered by `pull_request_target`, so that pull requests from forks get a token allowed to close them; it never checks out the pull request code.
