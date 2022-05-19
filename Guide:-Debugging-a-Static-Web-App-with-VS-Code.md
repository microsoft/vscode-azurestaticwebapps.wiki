Note: The debugging features referenced in this wiki page are available starting in v0.9.0 of the extension. 

This page covers how to setup locally debugging a Static Web App using Visual Studio Code and the Azure Static Web Apps CLI. This enables setting and hitting breakpoints in both your static web app and your Functions API.

If you're just getting started with Azure Static Web Apps, we highly recommend you read the [What is Azure Static Web Apps](https://docs.microsoft.com/en-us/azure/static-web-apps/overview) page from the Static Web Apps documentation. It gives a great overview of what you can do with Azure Static Web Apps and how they work.

## Prerequisites 🛠️ 

1. **Azure Static Web Apps extension for VS Code** - [View on Marketplace](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurestaticwebapps)

2. **Azure Functions extension for VS Code**  ( ✨ required to debug a Static Web App with an API locally) - [Install from Marketplace](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurefunctions)

3. **Azure Static Web Apps CLI** 0.8.0 or greater - [View on GitHub](https://github.com/Azure/static-web-apps-cli)

```
npm install -g @azure/static-web-apps-cli@latest
```

4. **Azure Functions Core Tools** ( ✨ required to debug a Static Web App with an API locally) - [View on GitHub](https://github.com/Azure/azure-functions-core-tools)

```
npm i -g azure-functions-core-tools@3 --unsafe-perm true
```

## Debug 🐞 

![Debugging a static web app](https://github.com/microsoft/vscode-azurestaticwebapps/blob/3ca9e429af992758b88cdc5340da71280f8570e9/resources/changelog/debugging.gif)

### Steps: 

Once you have installed the required prerequisites, and have a static web app project open in VS Code, follow these steps to begin debugging.

> Tip: Make sure you install your dependencies with `npm install` before trying to debug!

1. Go to the "Run and Debug" view.
2. In the dropdown, select "Azure Static Web Apps...".
3. Select the app you want to debug.
4. Click the green "Start debugging" button.

> Note: If your "Run and Debug" view looks like this, then click the "Show all automatic debug configurations." link.
<img width="429" alt="Screen Shot 2021-11-15 at 12 12 49 PM" src="https://user-images.githubusercontent.com/12476526/141824899-917f7d7a-7a28-4cfa-a616-d68c30b26c32.png">

### How does it work?

When you select the "Azure Static Web Apps..." debug item. The Azure Static Web Apps extension for VS Code looks for static web apps apps in your workspace. And then automatically figures out how to run the app you select using the [Azure Static Web Apps CLI](https://github.com/Azure/static-web-apps-cli). If you have an Azure Functions local project in your workspace, we'll automatically start debugging that too.

Once the Azure Static Web Apps CLI has started both your frontend, and your Functions backend (if preset), VS Code launches debugging both of them. Then you can utilize all of the amazing VS Code debugger features for both in your frontend, and Functions backend.

As amazing as that sounds, sometimes we aren't able to figure out how to run your app. If that's the case, you can provide your own configuration to us, and then select those. Go to the Troubleshooting section below to learn more about this process. We are always looking to improve our automatic debugging feature, so don't hesitate to let us know if it didn't work 😄 

## Troubleshooting 🔍 

### Install dependencies

Make sure you install dependencies using `npm install` inside the directory where your app lives.

### Using a swa-cli.config.json file

[Official SWA CLI Config Documentation](https://azure.github.io/static-web-apps-cli/docs/cli/swa-config)

If debugging doesn't work using the dynamic configuration, you can easily provide your own Azure Static Web Apps CLI configuration using a [`swa-cli.config.json`](https://azure.github.io/static-web-apps-cli/docs/cli/swa-config) file.

Here is an example `swa-cli.config.json` file for debugging a React app with a Functions API:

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

Once you create a `swa-cli.config.json` file in the root of your directory and add a configuration, it will show up in the list of apps to pick from when you select the "Azure Static Web Apps..." option in the "Run and Debug" view.

![Debug configs from SWA CLI config](https://user-images.githubusercontent.com/12476526/141512618-e607bc4b-c516-4e01-8fc5-fa993eb4b727.png)

### Override the run option

One common reason for needing a `swa-cli.config.json` file is to override the detected `run` option. For example, to run `npm run dev` instead of `npm start` to start your app, you would use the following:

```json
{
  "configurations": {
    "app": {
      "context": "http://localhost:3000",
      "run": "npm run dev"
    }
  }
}
```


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

### Still having issues?

😢  If you're unable to get debugging to work, please file an issue with the following information:
* Frontend framework (React, Angular, Next.JS, etc.)
* Do you have a Functions API?
* What is your apps' file structure? Where does your frontend code live? Where does your API live?
* Version information for: Functions Core Tools, Static Web Apps CLI, and Node.JS
* Did you try using a `swa-cli.config.json` file? If yes, please provide it.

[Submit an issue](https://github.com/microsoft/vscode-azurestaticwebapps/issues/new?title=Unable%20to%20debug%20%3CFRAMEWORK%20NAME%3E%20app)

Providing as much of this information as you can will help us diagnose and solve your issue as fast as possible 🥳