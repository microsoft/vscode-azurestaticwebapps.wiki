🚧  Under construction 🚧

This page will cover how to setup locally debugging a Static Web App using Visual Studio Code and the Azure Static Web Apps CLI. This enables setting and hitting breakpoints in both your static web app and your Functions API.

## Prerequisites 

1. Install the Azure Static Web Apps extension - [View on Marketplace](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurestaticwebapps)

Visit the [extension page](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurestaticwebapps) and click "Install".

2. Azure Static Web Apps CLI 0.8.0 or greater - [View on GitHub](https://github.com/Azure/static-web-apps-cli)

Install with `npm install -g @azure/static-web-apps-cli@latest` or by running the `Azure Static Web Apps: Install or Update Azure Static Web Apps CLI` command in VS Code.

3. Azure Functions Core Tools (required to debug a Static Web App with an API locally) - [View on GitHub](https://github.com/Azure/azure-functions-core-tools)

Install with `npm i -g azure-functions-core-tools@3 --unsafe-perm true` or by running the `Azure Functions: Install or Update Azure Functions Core Tools` command in VS Code.

## Setting it up

In order to debug a static web app with the awesome debugging features VS Code provides, you'll need to create and configure the following files.

* swa-cli.config.json - Contains configurations for running the Azure Static Web Apps CLI 
* .vscode/launch.json - Contains the debug configurations
* .vscode/tasks.json - Contains the tasks to start your Functions app and the Azure Static Web Apps CLI

## Help and Gotchas

### Navigate to localhost:4280, instead of your dev server location

Make sure you're browsing the app that is being served by the Azure Static Web Apps CLI, and not the app served by your dev server. For example, running `ng serve` to launch an Angular app will point to `http://localhost:4200` by default. However, the Azure Static Web Apps CLI serves on `http://localhost:4280` by default. This is important because the CLI will run `ng serve` and often times a browser is automatically opened to `http://localhost:4200`.

### 'context' and 'apiLocation' properties should be URLs not file paths

Make sure both your `context` and `apiLocation` properties in your SWA CLI configuration are URLs to your frontend app development server, and if you have an API, the `apiLocation` property should be the URL where your Functions app is served which by default is `http://localhost:7071`.

```json
{
  "configurations": {
    "app": {
      "context": "http://localhost:3000",
      "run": "npm start",
      "apiLocation": "http://localhost:7071"
    }
  }
}
```

## Convert existing Azure Static Web Apps CLI command to use swa-cli.config.json