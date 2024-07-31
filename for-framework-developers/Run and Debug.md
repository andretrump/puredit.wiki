To start developing, clone the repository and open it in VS Code. Then, install the dependencies using `npm install`.

## Debug the Visual Studio Code extension
To debug the Visual Studio Code extension proceed as follows:
- Select the "Run and Debug" view on the left.
- Select the debug configuration "Run Extension" and click the play button.
- Wait until the editor build is completed and an additional Visual Studio Code window opens.

The extension is then available in the newly opened window and the extension code running in VS Code can be debugged by setting breakpoints.

> **NOTE:** Only the actual VS Code extension running in the VS Code process can be debugged in this way, not the editor itself, since it runs in a webview!

## Debug the editor itself, the parser, or projections
To debug the editor itself, the parser, or projections, we recommend running the [example editor](https://github.com/andretrump/puredit/tree/main/apps/example) in the browser, since this allows us to use the VS Code debugger. We will show the process for the Python Editor, but the TypeScript editor works analogously.
- Load the projections you want to use in the [projections.ts file](https://github.com/andretrump/puredit/blob/main/apps/example/src/py/projections.ts) of the editor.
- Enter the code you want to use for testing in the [code file to be displayed](https://github.com/andretrump/puredit/blob/main/apps/example/public/examples/example.py).
- Press `Ctrl + Shift + P` and search the Command Palette for the command `Debug: Open JavaScript debug terminal` and execute it.
- In the debug terminal cd into `apps/example` and run `npm run dev`.
- Set a breakpoint in the place of the code you are interested in.
- When the dev server is running Ctrl-click the displayed URL of the running editor.
- The editor should then open in a browser window and stop at your breakpoint.

## Debug the generators
To debug the generators proceed as follows:
- Select the "Run and Debug" view on the left.
- Select the debug configuration "Run Generator" and click the play button.

Since the input parameters that are usually queried from the user during the generation cannot be passed through the debug console, they must be specified as env variables and command line parameters in the run configuration located in `.vscode/launch.json`.  The `launch.json` on the main branch contains a sample configuration: The command line arguments are passed as an array of strings under the property `args`. Further information about available parameters can be obtained by running the respective generator with the `--help` flag.

The subprojection resolutions and the desired usages of undeclared variables must be specified through environment variables:
- `SUBPROJECTION_RESOLUTION`: Contains a two-dimensional array of numbers: Each array of numbers represents the subprojection resolutions for one projection. Usually, the generator asks the user a series of questions with multiple choices for each projection to obtain the correct mapping for the subprojections. The numbers in one array of numbers are the indices of the options the user would have selected for one projection.
- `UNDECLARED_VAR_USAGES`: Contains an array of strings indicating the way each undeclared variable is treated. The following values are allowed:
    - `"c"`: Treat as context variable
    - `"a"`: Treat template argument
    - `"i"`: Ignore the undeclared variable<br/>
