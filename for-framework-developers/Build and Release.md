## Building and Releasing the VS Code Extension
To build the VS Code Extension and create a new GitHub Release, use the corresponding GitHub Workflow [Release Extension](https://github.com/andretrump/puredit/actions/workflows/release-extension.yml). The workflow must be triggered manually. To do so, proceed as follows:
- Go to the [Release Extension](https://github.com/andretrump/puredit/actions/workflows/release-extension.yml) workflow.
- Click "Run workflow".
- In the `Version` field enter a new [semantic version](https://semver.org/) for the extension, e.g. `0.0.10`.<br/>
**NOTE:** The new version must be higher than the current one! You can find the current version in the `version` field of the [`package.json`](https://github.com/andretrump/puredit/blob/main/vscode-extension/extension/package.json) of the package `puredit-code`.
- Click the button "Run workflow".

The GitHub then builds the VS Code extension and creates a new Release where you can download the newly built `vsix` file.

If you want to build the VS Code extension manually, proceed as follows:
- Clone the repository and install the dependencies using `npm install`.
- Then run `npm run pack --prefix vscode-extension/extension` in the root directory of the repository.

## Building the Example Editor
The [example editor](https://github.com/andretrump/puredit/tree/main/apps/example) is automatically built, packaged into a Docker image, and published to Docker Hub as [andretrump/puredit-example](https://hub.docker.com/r/andretrump/puredit-example) after each push to the main branch.

If you want to build the example editor manually, proceed as follows:
- Clone the repository and install the dependencies using `npm install`.
- Then run `npm run build:example` in the root directory of the repository.