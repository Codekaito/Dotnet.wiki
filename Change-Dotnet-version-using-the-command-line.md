To change the version of dotnet using the command line, follow these steps:

1. Open the command prompt or terminal.
2. Use the following commands to list the available dotnet versions:

   - Windows:

        ```
        dotnet --list-sdks
        ```

   - macOS and Linux:

        ```
        dotnet --list-sdks
        ```

3. Select the version of dotnet that you want to use.
4. Use the following command to set the dotnet version as the default:

   - Windows:

        ```
        dotnet new globaljson --sdk-version <version>
        ```

   - macOS and Linux:

        ```
        echo '{ "sdk": { "version": "<version>" } }' > global.json
        ```

5. Replace <version> with the selected dotnet version.
6. Verify that the dotnet version has been changed by running the following command:

   ```
   dotnet --version
   ```