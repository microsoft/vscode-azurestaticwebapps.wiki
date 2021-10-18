🚧 Under construction 🚧

This page will cover how to setup locally debugging a Static Web App using Visual Studio Code and the Azure Static Web Apps CLI.

## Prerequisites 

1. Azure Static Web Apps CLI - [GitHub](https://github.com/Azure/static-web-apps-cli)

Install by running `npm install -g @azure/static-web-apps-cli`

2. Azure Functions Core Tools (required to debug a Static Web App with an API locally) - [GitHub](https://github.com/Azure/azure-functions-core-tools)

Install by running `npm i -g azure-functions-core-tools@3 --unsafe-perm true`

## Setting it up

In order to debug a static web app with the awesome debugging features VS Code provides, you'll need to create and configure the following files.

* swa-cli.config.json - Contains configurations for running the Azure Static Web Apps CLI 
* .vscode/launch.json - Contains the debug configurations
* .vscode/tasks.json - Contains the tasks to start your Functions app and the Azure Static Web Apps CLI

## Help and Gotchas

* Make sure both your `context` and `apiLocation` properties in your SWA CLI configuration are URLs to your frontend app development server, and if you have an API, the `apiLocation` property should be the URL where your Functions app is served which by default is `http://localhost:7071`.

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