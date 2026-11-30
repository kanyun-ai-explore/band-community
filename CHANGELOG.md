# Band Changelog

## 插件 SDK 3.45.0

- 插件可以直接从 SDK 获得项目页插槽的类型，包括面板、布局、停靠区、阶段界面和协作操作。通过 SDK 为这些位置开发插件时，可以直接使用对应的类型检查。
- SDK 导出 `ArtifactDialog`、`ArtifactDialogRequest` 和 `StageArtifactDialogRequest`，供插件请求打开产物弹窗。现有弹窗服务的接口保持兼容。
