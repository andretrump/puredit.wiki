To start developing, clone the repository and open it in VS Code. Then, install the dependencies using `npm install`.

### Debugging the Visual Studio Code extension
To debug the Visual Studio Code extension proceed as follows:
- Select the "Run and Debug" view on the left.
- Select the debug configuration "Run Extension" and click the play button.
- Wait until the editor build is completed and an additional Visual Studio Code window opens.

The extension is then available in the newly opened window and the extension code running in VS Code can be debugged by setting breakpoints.

> **NOTE:** Only the actual VS Code extension running in the VS Code process can be debugged in this way, not the editor itself, since it runs in a webview!

### Debugging the editor itself, the parser, or projections
To debug the editor itself, the parser, or projections, we recommend running the [example editor](https://github.com/andretrump/puredit/tree/main/apps/example) in the browser, since this allows us to use the VS Code debugger. We will show the process for the Python Editor, but the TypeScript editor works analogously.
- Load the projections you want to use in the [projections.ts file](https://github.com/andretrump/puredit/blob/main/apps/example/src/py/projections.ts) of the editor.
- Enter the code you want to use for testing in the [code file to be displayed](https://github.com/andretrump/puredit/blob/main/apps/example/public/examples/example.py).
- Press `Ctrl + Shift + P` and search the Command Palette for the command `Debug: Open JavaScript debug terminal` and execute it.
- In the debug terminal cd into `apps/example` and run `npm run dev`.
- Set a breakpoint in the place of the code you are interested in.
- When the dev server is running Ctrl-click the displayed URL of the running editor.
- The editor should then open in a browser window and stop at your breakpoint.