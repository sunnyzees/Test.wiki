RocksDbConfigHandler = (store, options) =>
                {
                    var field = options.GetType().GetField("dbOptions", BindingFlags.NonPublic | BindingFlags.Instance);
                    Native.Instance.rocksdb_options_set_periodic_compaction_seconds(
                        (field.GetValue(options) as DbOptions).Handle, 10000);
                }