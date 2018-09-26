# Sync

```cs
var bytes = File.ReadAllBytes(path);
// なんらかの方法でByte列を得る

var context = new VRMImporterContext();

context.ParseGlb(bytes);

// metaを取得
bool createThumbnail=true;
var meta = context.ReadMeta(createThumbnail);

var thumbnail = meta.Thumbnail;

context.LoadAsync(_ =>
{
    context.ShowMeshes();
    var go = context.Root;
    // load完了
},
Debug.LogError);
```
