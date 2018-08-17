# Sync

```cs
    Debug.LogFormat("{0}", path);
    var context = new VRMImporterContext();

    var file = File.ReadAllBytes(path);
    context.ParseGlb(file);

    m_texts.UpdateMeta(context);
    //UniJSON.JsonParser.Parse(context.Json);

    VRMImporter.LoadVrmAsync(context, SetModel);
```

# Async

# Async(Task)
