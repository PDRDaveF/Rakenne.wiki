# How do I add it to my solution?

Currently you need to clone the repo and reference the projects, however it is planned to place the various implementations into NuGet packages.

# How do I add it to my project?

In program.cs you use the ConfigureAppConfiguration extension and Rakenne's `AddDataSource<T>` where T is the implementation you wish to use. The below example is adding the CosmosDB SQL implementation.

`public static IWebHostBuilder CreateWebHostBuilder(string[] args) =>
    WebHost.CreateDefaultBuilder(args)
        .ConfigureAppConfiguration((context, configuration) => { configuration.AddDataSource<CosmosDB>(context); })
        .UseStartup<Startup>();`

You then need to bind your values in the same you would with any other configuration source, for example:

`public void ConfigureServices(IServiceCollection services)
{
    services.AddOptions<MyApiSettings>();
    services.Configure<MyApiSettings>(Configuration.GetSection("root:parent:child"));
    services.AddMvc().SetCompatibilityVersion(CompatibilityVersion.Version_2_2);
}`

# How do I get the values?

If not using a implementation that refreshes on an update to the settings, you just need to inject `IOptions<YourClass>` into the relevant constructors, if you are using refreshed settings then it's `IOptionsSnapshot<YourClass>` you need to inject.