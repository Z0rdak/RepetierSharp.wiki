# Examples

## Big example with demo server

```csharp
using System.Text.Json;
using RepetierSharp;
using RepetierSharp.Control;
using RepetierSharp.Internal;
using RepetierSharp.Models.Commands;
using RepetierSharp.Util;
using LogLevel = Microsoft.Extensions.Logging.LogLevel;

public class DemoWorker : BackgroundService
{
    private readonly ILogger<DemoWorker> _logger;
    private readonly RepetierConnection repetierConnection;

    public DemoWorker(ILogger<DemoWorker> logger)
    {
        _logger = logger;
        using var factory = LoggerFactory.Create(builder =>
        {
            builder.AddConsole()
                .AddDebug()
                .SetMinimumLevel(LogLevel.Information);
        });

        var repLogger = factory.CreateLogger<RepetierConnection>();
        var repetierLab1ApiKey = "7075e377-7472-447a-b77e-86d481995e7b";
        var host = "demo4010.repetier-server.com";
        repetierConnection = new RepetierConnection.RepetierConnectionBuilder()
            .WithLogger(repLogger)
            .WithWebsocketHost($"wss://{host}/socket/?apiKey={repetierLab1ApiKey}")
            .WithHttpHost($"https://{host}/")
            .UseSession(new RepetierSession(new ApiKeyAuth(repetierLab1ApiKey), 10))
            .WithEventFilter(e => e is EventConstants.TEMP or EventConstants.LOG)
            .WithCommandFilter(cmd => cmd is EventConstants.TEMP or EventConstants.LOG)
            .ScheduleServerCommand(RepetierTimer.Timer30, new StateListCommand(false))
            .SchedulePrinterCommand(RepetierTimer.Timer30, ListJobsCommand.AllJobs, "Delta")
            .SchedulePrinterCommand(RepetierTimer.Timer30, ListJobsCommand.AllJobs, "Cartesian")
            .SchedulePrinterCommand(RepetierTimer.Timer30, ListJobsCommand.AllJobs, "SainSmart_INFI_20")
            .Build();

        repetierConnection.ConnectedAsync += async (connectedArgs) =>
        {
            _logger.LogInformation("{} to repetier server: {scheme}://{host}{res}",
                connectedArgs.Reconnect ? "Reconnected" : "Connected",
                connectedArgs.Url.Scheme.ToString(),
                connectedArgs.Url.Host.ToString(),
                connectedArgs.Url.AbsolutePath);

            var info = await repetierConnection.GetRemoteServer().GetServerInfo();
            if ( info != null )
            {
                var printerSlugs = info.Printers.Select(p => p.Slug).ToList();
                _logger.LogInformation("ServerInfo\n\t- Name: {servername} ({variant} v{version})\n\t- Printer: [{printer}]\n\t- UUID: {uuid}\n\t- API-Key: {apikey}",
                    info.ServerName, info.Name, info.Version, string.Join(", ", printerSlugs), info.ServerUUID, info.ApiKey);

                printerSlugs.ForEach(async printerSlug =>
                {
                    var remotePrinter = repetierConnection.GetRemotePrinter(printerSlug);
                    // ...
                    await repetierConnection.SendPrinterCommand(ListModelsCommand.Instance, printerSlug);
                });
            }
        };

        repetierConnection.SessionEstablishedAsync += (r) =>
        {
            _logger.LogInformation("Session established: {}", JsonSerializer.Serialize(r));
            return Task.CompletedTask;
        };

        repetierConnection.PrintStartFailedAsync += (args) =>
        {
            _logger.LogInformation("PrintStart Failed: {}", JsonSerializer.Serialize(args));
            return Task.CompletedTask;
        };

        repetierConnection.HttpRequestFailedAsync += (HttpContextEventArgs args) => Task.CompletedTask;
        repetierConnection.PrintStartedAsync += (PrintJobStartedEventArgs args) => Task.CompletedTask;
        repetierConnection.PrintFinishedAsync += (PrintJobFinishedEventArgs args) => Task.CompletedTask;
        repetierConnection.PrintKilledAsync += (PrintJobKilledEventArgs args) => Task.CompletedTask;
        repetierConnection.EventReceivedAsync += (EventReceivedEventArgs args) => Task.CompletedTask;
        repetierConnection.PrinterStateReceivedAsync += (StateChangedEventArgs args) => Task.CompletedTask;
        repetierConnection.RepetierResponseReceivedAsync += (ResponseReceivedEventArgs args) => Task.CompletedTask;
        repetierConnection.LayerChangedAsync += (LayerChangedEventArgs args) => Task.CompletedTask;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await repetierConnection.Connect();

        while (!stoppingToken.IsCancellationRequested)
        {
            if ( _logger.IsEnabled(LogLevel.Information) )
            {
                //_logger.LogInformation("Worker running at: {time}", DateTimeOffset.Now);
            }

            await Task.Delay(10000, stoppingToken);
        }
    }
}


```