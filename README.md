# ASP.NET Core IIS Local Development

A ready-to-use ASP.NET Core boilerplate for developing and testing applications directly under IIS — no need to publish every time. Just build and refresh your browser.

This project is based on my own research and practical exploration of ASP.NET Core hosting on IIS without publishing.
Created to help developers simplify and speed up their local IIS development workflow.

Run and debug **ASP.NET Core** applications directly in **IIS** — no publish step required.

## Key feature

This project solves common development pain point when working with local IIS:

> Could not copy "obj\Debug\net9.0\\[project].dll" to
"bin\Debug\net9.0\\[project].dll". The process cannot access the file 'bin\Debug\net9.0\\[project].dll'
because it is being used by another process. The file is locked by: "IIS Worker Process (18128)"

## 💡 How it works

This guide describes how to configure an IIS and ASP.NET Core project so that your app
builds directly into the IIS web root, making it ready to run immediately after building.
It uses standard tooling — no custom scripts or hacks.

### 💎 Why this matters

When working on real-world deployments that use IIS, this setup saves tons of time by letting you:

- Debug configuration issues early.
- Avoid mismatches between IIS Express and IIS.
- Keep an instant feedback loop while coding.
- No need to publish after every change.

## ⚙️ Environment setup
**Key prerequisites and features:**
1. IIS installed and configured on your local machine.
2. ASP.NET Core Hosting Bundle installed to enable IIS to host ASP.NET Core applications.
3. Project configured to build directly into the IIS web root:
   * `web.config` configured for ASP.NET Core hosting.
   * Launch profile for IIS in `launchSettings.json`.
   * `app_offline.htm` created during build to avoid file locks.

Detailed instructions below.

## IIS setup

1. Ensure IIS is installed on your machine (Windows Features > Internet Information Services).
2. Install the [.NET Core Hosting Bundle](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/iis/?view=aspnetcore-9.0&tabs=visual-studio#install-the-net-core-hosting-bundle) to enable ASP.NET Core apps to run on IIS.
3. Open IIS Manager (`inetmgr`).
4. Add a new website (or configure existing): 

![Browser showing the app running in IIS](docs/images/add-iis-website.png)

5. Set the physical path to your web project directory, e.g., `D:\Development\AspNetCore.IIS.LocalDev\AspNetCore-IIS-LocalDev\src\AspNetCore.SergDrozdov.IIS.LocalDev.WebUI`.

   _**Note:** This is not `bin\Debug\net9.0` folder path._

6. Type `http://aspnetcore/` as the host name (or any other you prefer).

7. Open Application Pools in IIS Manager.
   - Right-click your app's application pool and select **Basic Settings**.
   - Configure the application pool to use **No Managed Code**:

![Browser showing the app running in IIS](docs/images/application-pool.png)

## 🛠️ Project setup

### Create **web.config** or edit existing one
```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
    <location path="." inheritInChildApplications="false">
        <system.webServer>
            <handlers>
                <add name="aspNetCore" path="*" verb="*" modules="AspNetCoreModuleV2" resourceType="Unspecified" />
            </handlers>
            <aspNetCore processPath="bin\Debug\net9.0\AspNetCore.SergDrozdov.IIS.LocalDev.WebUI.exe" arguments="" stdoutLogEnabled="false" hostingModel="InProcess">
                <environmentVariables>
                    <environmentVariable name="ASPNETCORE_ENVIRONMENT" value="Development" />
                </environmentVariables>
            </aspNetCore>
        </system.webServer>
    </location>
</configuration>
```

### Edit **launchSettings.json**
```json
{
  "$schema": "https://json.schemastore.org/launchsettings.json",
  "profiles": {
    "http": {
      "commandName": "Project",
      "launchBrowser": true,
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      },
      "dotnetRunMessages": true,
      "applicationUrl": "http://localhost:5050"
    },
    "https": {
      "commandName": "Project",
      "launchBrowser": true,
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      },
      "dotnetRunMessages": true,
      "applicationUrl": "https://localhost:7070;http://localhost:5050"
    },
    "Container (Dockerfile)": {
      "commandName": "Docker",
      "launchBrowser": true,
      "launchUrl": "{Scheme}://{ServiceHost}:{ServicePort}",
      "environmentVariables": {
        "ASPNETCORE_HTTPS_PORTS": "8081",
        "ASPNETCORE_HTTP_PORTS": "8080"
      },
      "publishAllPorts": true,
      "useSSL": true
    },
    "IIS": {
      "commandName": "IIS",
      "workingDirectory": "D:\\Development\\AspNetCore.IIS.LocalDev\\AspNetCore-IIS-LocalDev\\src\\AspNetCore.SergDrozdov.IIS.LocalDev.WebUI",
      "launchBrowser": true,
      "launchUrl": "http://aspnetcore/",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  },
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iis": {
      "applicationUrl": "http://aspnetcore/",
      "sslPort": 0
    }
  }
}
```

### Edit **Project file (.csproj)**

Add the following targets to your `.csproj` file to create and remove `app_offline.htm` during build. This ensures IIS can overwrite files without locking issues.
```xml
<Target Name="CreateAppOffline" BeforeTargets="Build">
    <ItemGroup>
        <AppOfflineFile Include="D:\Development\AspNetCore.IIS.LocalDev\AspNetCore-IIS-LocalDev\src\AspNetCore.SergDrozdov.IIS.LocalDev.WebUI\app_offline.htm" />
    </ItemGroup>
    <WriteLinesToFile File="@(AppOfflineFile)" Lines="The application is offline for maintenance." Overwrite="true" />
</Target>

<Target Name="RemoveAppOffline" AfterTargets="Build">
    <ItemGroup>
        <AppOfflineFile Include="D:\Development\AspNetCore.IIS.LocalDev\AspNetCore-IIS-LocalDev\src\AspNetCore.SergDrozdov.IIS.LocalDev.WebUI\app_offline.htm" />
    </ItemGroup>
    <Delete Files="@(AppOfflineFile)" />
</Target>
```

## 🌐 Edit code and see changes instantly

1. Open the solution in Visual Studio.
2. Change the code in `Program.cs` or any other file.
3. Build the project (Ctrl+Shift+B).
4. Open your browser to `http://aspnetcore/` (or refresh if already open).
5. See your changes!

After each build, refresh your browser — the updated code is served directly by IIS.

## Summary

This setup allows you to develop and test your ASP.NET Core applications in an environment that closely mirrors production, all while maintaining a fast and efficient workflow.
Now you can focus on coding without the overhead of constant publishing.

There's no need to restart IIS or the application pool; just build and refresh.
No more build errors due to locked files:
```
1>C:\Program Files\Microsoft Visual Studio\2022\Professional\MSBuild\Current\Bin\amd64\Microsoft.Common.CurrentVersion.targets(4886,5):
warning MSB3026: Could not copy "obj\Debug\net9.0\AspNetCore.SergDrozdov.IIS.LocalDev.WebUI.dll" to
"bin\Debug\net9.0\AspNetCore.SergDrozdov.IIS.LocalDev.WebUI.dll".
Beginning retry 1 in 1000ms.
The process cannot access the file 'bin\Debug\net9.0\AspNetCore.SergDrozdov.IIS.LocalDev.WebUI.dll'
because it is being used by another process. The file is locked by: "IIS Worker Process (18128)"
```

## 👨‍💻 Author

Created by [Sergey Drozdov](https://sd.blackball.lv/en)  
Follow for more .NET tips and projects.

<p align="center">
  <sub>Built with &#128420; by Sergey Drozdov</sub>
</p>