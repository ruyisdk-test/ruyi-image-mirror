# ruyi-image-mirror

镜像自

+ <https://github.com/ruyisdk/packages-index/>

镜像到

+ <https://github.com/ruyisdk-test/ruyi-image-mirror/tree/packages-index/>
+ <https://gitee.com/ruyisdk/packages-index/>

要为当前上游提交手动打包，在 Actions 的 **Mirror update and auto release** 中选择 **Run workflow**，勾选 `force_package`。也可以在本仓库运行 `gh workflow run sync-and-release.yml -f force_package=true`。两个镜像站使用同一份 `images.tar.zstd`，标签为 UTC 日期 `YYYYMMDD`，同一天已有的 release 不会被覆盖。
