# Welcome to diol

> We've made a really short [video](https://youtu.be/dCU9D5bNDi4) about how to install and use `Diol`. 
>
> Please don't forget to like the video and subscribe to the channel (^_^)

## Prerequisites

#### Visual studio extension

1. Open your VS
2. Go to `Extensions` -> `Manage Extensions` 
3. Search `Diol`
4. Install

#### How to open the extension

1. Go to `Views` -> `Other Windows` -> `Diol` ("IO" icon)
2. The tool window should be opened
3. You can attach it to some place. 
4. Don't forget to click `Sync` button

![image](https://github.com/Dotnet-IO-logger/core/assets/11881977/155f5e71-0a75-47bf-a6ae-4e10270ab4dd)

Cool, now we are ready to start!

## How to use

1. Create new asp.net core application or use our example [link](https://github.com/Dotnet-IO-logger/Playground). *In the example we will show our sample*. 
![image](https://github.com/Dotnet-IO-logger/core/assets/11881977/b874c7d3-e8f2-466f-a36b-fe27e6629ee2)

2. Add several things (if you created your own app):
* in `Program.cs` -> `builder.Services.AddHttpClient();`
* in `Program.cs` -> `app.UseHttpLogging();`
* in `appsettings.Development.json`
```json
{
  "DetailedErrors": true,
  "Logging": {
    "LogLevel": {
        // your settings here
    },
    "EventSource": {
      "LogLevel": {
        "Default": "None",
        // enable http logs
        "System.Net.Http.HttpClient": "Trace"
      }
    }
  }
}
```

3. Run your application
> [!NOTE]
> There is a known issue where Visual Studio debugger may cause invalid Activity IDs to be generated. Either don't run this sample under the debugger
> or set a breakpoint at the beginning of Main and evaluate the expression 'System.Threading.Tasks.TplEventSource.Log.TasksSetActivityIds = false' in
> the immediate window before continuing to work around the issue.
>
> [Documentation](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/eventsource-activity-ids)

4. Open Diol

5. Click `Start` in `Diol Tool windows`
![image](https://github.com/Dotnet-IO-logger/core/assets/11881977/ec9c6599-1e1f-48cc-9e63-5b4548976aa4)

6. Add breakpoint to `/api/process-id` endpoint.

7. Navigate to swagger page (http://localhost:[<your_port>]/swagger

8. Call `GET` `/api/process-id`

9. You should see a new row in 'Aspnet core' tab (Diol tool window)
![image](https://github.com/Dotnet-IO-logger/core/assets/11881977/289b7370-bf4b-4353-bd22-1ff2199534cf)

10. Press `Continue debugging` and return to `Diol`

11. You also can click on row and see detail information!
![image](https://github.com/Dotnet-IO-logger/core/assets/11881977/d9549101-ba5a-4672-be24-c5e5bf9e909a)

12. **Congrats!**

## More information

### How to setup logs

#### Http

1. Add `builder.Services.AddHttpClient();` in `program.cs`
2. Update `appsettings.development.json`
```json
"EventSource": {
      "LogLevel": {
        "Default": "None",
        "System.Net.Http.HttpClient": "Trace"
      }
    }
```


#### Aspnet

1. Add in `program.cs`
```c#
builder.Services.AddHttpLogging(options =>
{
    options.LoggingFields = HttpLoggingFields.All;
});
```

2. Add `app.UseHttpLogging();` in `program.cs`
3. Update `appsettings.development.json`
```json
"EventSource": {
      "LogLevel": {
        "Default": "None",
        "Microsoft.AspNetCore.HttpLogging.HttpLoggingMiddleware": "Trace"
      }
    }
```

#### EntityFramework

1. Add EF to your project
2. Update `appsettings.development.json`
```json
"EventSource": {
      "LogLevel": {
        "Default": "None",
        "Microsoft.EntityFrameworkCore": "Trace"
      }
    }
```