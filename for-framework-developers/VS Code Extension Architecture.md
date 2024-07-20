The projectional editor is integrated into VS Code via an extension that provides a [Custom Text Editor](https://code.visualstudio.com/api/extension-guides/custom-editors#custom-text-editor) as explained in the official documentation of the [VS Code Extension API](https://code.visualstudio.com/api).

## Custom Text Editor
The custom text editor consists of two main components: The actual VS Code extension as defined in the [official documentation](https://code.visualstudio.com/api) and 0..n webviews displaying the projectional editors. The two components communicate via messages. For example,  the VS Code extension notifies the projectional editors about changes in the configuration via a message. Also, the projectional editor informs the extension about changes made to the document through a message.

![Extension Architecture](https://raw.githubusercontent.com/wiki/andretrump/puredit/assets/extension-architecture.svg)

However, since every keystroke in the projectional editor causes a message and there is no way to make sure incoming messages are processed sequentially in the VS Code extension, messages sent from the webview follow a simple request-response protocol and the projectional editor ensures, it does only send a new message, once the VS Code extension has replied to the previous message with a response to indicate the processing has completed. The messages sent from the VS Code extension to the projectional editors do not require responses since here no serialization is required.

This serialization functionality on the projectional editor's side is encapsulated in the `VsCodeMessenger`. The structure and types of messages are defined in the package [`webview-interface`](https://github.com/andretrump/puredit/blob/main/vscode-extension/webview-interface/index.ts).

On the VS Code extension's side, the processing of incoming messages and other events is encapsulated in the class `EventProcessor` while the extensions state is kept in the `EditorRegistry`, which holds all currently opened projectional editors, and the `DocumentRegistry`, which holds all documents opened in at least one projectional editor.

## Additional Contributions
Besides custom text editors, VS Code provides some additional [contribution points](https://code.visualstudio.com/api/references/contribution-points) one can use to extend VS Code. We these to provide JSON and YAML validation and provide a button to reload all projectional editors since this is required for changes made to declarative projections to take effect.

### JSON and YAML Validation
To provide JSON validation, we use the contribution point [`jsonValidation`](https://code.visualstudio.com/api/references/contribution-points#contributes.jsonValidation) and simply link our JSON schema. Since VS Code does not provide a native way to validate YAML, add the [YAML extension by Read Hat](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml) under [`extensionDependencies`](https://code.visualstudio.com/api/references/extension-manifest) and add a setting on startup of the extension to also validate YAML-based projections through our JSON schema.

### Reload Button
The logic to reload all projectional editors is registered with VS Code as a [`command`](https://code.visualstudio.com/api/references/contribution-points#contributes.commands). This command is referenced by a [`menu`](https://code.visualstudio.com/api/references/contribution-points#contributes.menus) we use to display the reload button if at least one projectional editor is opened.