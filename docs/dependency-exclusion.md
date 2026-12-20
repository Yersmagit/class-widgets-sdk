# 打包插件时的依赖去重

主程序发布时会附带清单，列出正式版里实际包含、可以给插件复用的依赖。SDK 打包插件时会读取清单，排除完全相同的依赖。

## 生成

每次发布时，都会生成清单 `plugin-runtime-<OS>-<ARCH>.json`。清单作为 Release 资产上传。

#### 示例

```json
{
  "schema": 1,
  "kind": "class-widgets-2-plugin-runtime",
  "host_version": "2.0.1.0",
  "plugin_api_version": "0.7.0",
  "python": {"implementation": "cpython", "version": "3.12", "platform": "win32", "machine": "amd64"},
  "provides": {
    "requests": {"version": "2.34.2", "top_level": ["requests"]}
  }
}
```

*`provides` 里是规范化后的包名和版本，`python` 用来匹配打包环境。*

## SDK 排除规则

仅当最新的 Class Widgets 2 正式版附带依赖清单时，SDK 才会在打包插件时排除重复依赖。

SDK 排除重复依赖时，会从主程序最新的两个正式版、两个预览版所提供的依赖清单中，取交集，然后在打包插件时排除他们。
含有清单的版本数量较少时，只按有清单的版本排除。
