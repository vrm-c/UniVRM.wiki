今回は、メンテナンスリリースです。
リポジトリの構成を変更しました。
v0.46からの機能変更は無いので更新しなくても問題ありません。

before

```
UniVRM
  + MToon(SubModule)
  + UniGLTF(SubModule)
     + DepthFirstScheduler(SubModule)
     + UniHumanoid(SubModule)
     + UniJSON(SubModule)
```

after

```
Assets/
  + VRM
    + MToon(SubModule)
    + UniGLTF(合体)
       + DepthFirstScheduler(合体)
       + UniHumanoid(合体)
       + UniJSON(合体)
```

* MToon以外のSubModuleをUniVRMリポジトリに統合しました
* 単体のUnityProjectとして使えるようになりました(変更前は、Assetsの中にcloneする必要があった)
