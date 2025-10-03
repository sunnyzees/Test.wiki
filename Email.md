public class EmailBatchTransformer 
    : ITransformer<string, Alert, KeyValuePair<string, string>>
{
    private IProcessorContext context;
    private IKeyValueStore<string, List<Alert>> store;
    private const int MaxBatchSize = 1000;
    private static readonly TimeSpan FlushInterval = TimeSpan.FromMinutes(5);

    public void Init(IProcessorContext context)
    {
        this.context = context;
        store = (IKeyValueStore<string, List<Alert>>)context.GetStateStore("email-batch-store");

        // flush every 5 minutes
        context.Schedule(FlushInterval, PunctuationType.WALL_CLOCK_TIME, FlushAll);
    }

    public KeyValuePair<string, string> Transform(string key, Alert value)
    {
        const string GLOBAL_KEY = "ALL";  // single bucket
        var batch = store.Get(GLOBAL_KEY) ?? new List<Alert>();
        batch.Add(value);

        if (batch.Count >= MaxBatchSize)
        {
            SendEmailBatch(batch);
            store.Put(GLOBAL_KEY, new List<Alert>()); // reset
        }
        else
        {
            store.Put(GLOBAL_KEY, batch);
        }

        return KeyValuePair.Create(GLOBAL_KEY, "buffered");
    }

    private void FlushAll(long timestamp)
    {
        const string GLOBAL_KEY = "ALL";
        var batch = store.Get(GLOBAL_KEY);
        if (batch != null && batch.Count > 0)
        {
            SendEmailBatch(batch);
            store.Put(GLOBAL_KEY, new List<Alert>());
        }
    }

    private void SendEmailBatch(List<Alert> alerts)
    {
        Console.WriteLine($"EMAIL (Streamiz): {alerts.Count} alerts");
        // TODO: real email sending
    }

    public void Close() { }
}


var builder = new StreamBuilder();

builder.Stream<string, Alert>("alerts-topic")
       .Transform(() => new EmailBatchTransformer(), new[] { "email-batch-store" });

builder.AddStateStore(
    Stores.KeyValueStoreBuilder(
        Stores.PersistentKeyValueStore("email-batch-store"),
        new StringSerDes(),
        new JsonSerDes<List<Alert>>()
    )
);

var topology = builder.Build();
