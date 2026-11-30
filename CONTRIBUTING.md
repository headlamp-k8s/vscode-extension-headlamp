# Contributing to the Headlamp Extension for VS Code

Thank you for your interest in contributing! This repository holds the
[Headlamp](https://headlamp.dev) extension for Visual Studio Code, and
contributions follow the Headlamp contribution process:

- [Contributing guidelines](https://headlamp.dev/docs/latest/contributing/)
- [Code of Conduct](https://github.com/kubernetes-sigs/headlamp/blob/main/code-of-conduct.md)
- [#headlamp](https://kubernetes.slack.com/messages/headlamp) channel in the Kubernetes Slack
- [Monthly community meeting](https://zoom-lfx.platform.linuxfoundation.org/meetings/headlamp)

## Working on the extension

```bash
npm install
npm run compile
npm run lint
npm test
```

To try your changes, open this repository in VS Code and start the **Run Extension**
launch configuration (F5). It opens a new VS Code window with the extension loaded.

The extension's commands run and create Headlamp plugins, so see the
[Headlamp development guide](https://headlamp.dev/docs/latest/development/) for the
dependencies they need.

## Pull requests

- Keep each pull request to one change where you can.
- Start commit messages with the area you changed, for example
  `addRunHeadlampCommand: Check if workspace is open yet`.
- Add a note to `CHANGELOG.md` for changes users will notice.
- Sign off every commit (`git commit -s`), as the other Headlamp repositories
  require.

## Security issues

Do not report security issues in public issues or pull requests. Follow the
[security issues](https://headlamp.dev/docs/latest/contributing/#security-issues)
section of the Headlamp contributing guidelines.
