# Submitting a plugin

Plugins from other authors are built from their own public repository, reviewed, and signed into the official list. Your code stays in your repository under your license.

## Requirements

- The plugin follows the [rules](https://github.com/dotChaosGate/ChaosGate/blob/main/docs/PLUGINS.md#rules).
- The source is public on GitHub and builds with the .NET 8 SDK against `ChaosGate.Framework.dll`.
- `InternalName` is not used by another plugin in the list.
- `Author` in `plugin.json` is the name you want shown.
- You have tested the plugin in game yourself.
- If you used AI to write it, say so in the pull request.

## Pull request

Add `submissions/<InternalName>/manifest.json`, using [ExamplePlugin](ExamplePlugin/manifest.json) as the template:

| Field | Meaning |
|---|---|
| `InternalName` | Same as in `plugin.json`. |
| `Repository` | HTTPS URL of the GitHub repository. |
| `Commit` | Full commit hash to build. |
| `Project` | Path of the `.csproj` in the repository. |
| `Owners` | GitHub accounts that may send updates. |
| `Changelog` | What changed in this version. |

For an update, change `Commit` and `Changelog` in the same file. The version in `plugin.json` at that commit must be higher than the one in the list.

## Review

The code at that commit is read in full, built from that commit and started in game. We may ask for changes in the pull request. Once merged, the plugin is signed and published with the next plugin release.

A published plugin can be revoked if a later version breaks the rules or the game.
