# Json 转 Dart Entity
在Flutter项目的 `lib` 目录及其 `子目录` 下，`iFlutter` 支持 `Json` 转 `Dart Entity` 功能，在其他目录下该功能不可用，使用效果如下：

![J2D动效](https://raw.githubusercontent.com/YangLang116/iFlutter/main/configs/gen_entity.gif)

- 默认生成的 `Dart Entity` 是支持 `空安全` 的，如果项目还没适配到 `Flutter2.x` 版本，通过修改 `iFlutter` 配置即可，配置如下：

![J2D配置](https://raw.githubusercontent.com/YangLang116/iFlutter/main/configs/config_flutter_2.png)

- 填写类名时，采用**驼峰命名法**。

# Dart Entity 补全 `fromJson`、`toJson` 方法
对于新的实体类，可以通过上一节 `Json 转 Dart Entity` 工具自动生成。针对项目中已有的类，那我们又该如何生成 `toJson` 和 `fromJson` 方法呢？先看使用效果：

![Gen动效](https://raw.githubusercontent.com/YangLang116/iFlutter/main/configs/generate_to_from_json.gif)

- 官方插件 `Dart` 已经提供了生成 `Constructor`、`Named Constructor` 和 `toString`方法，而 `iFlutter` 的 `fromJson` 和 `toJson` 正好加强了官方对类的 `fix(补全)` 吧。

# `Live Template`
使用效果：

![Live Template 动效](https://raw.githubusercontent.com/YangLang116/iFlutter/main/configs/live_code.gif)

使用说明：

快捷键 | 代码片段
:--: | :--:
importM | `import 'package:flutter/material.dart`;
importC | `import 'package:flutter/cupertino.dart`;
f_Column | `Column(...)`
f_Container | `Container(...)`
f_GestureDetector | `GestureDetector(...)`
f_Row | `Row(...)`
f_Stack |  `Stack(...)`
f_Text | `Text(...)`

代码细节：

![Live Template 配置](https://raw.githubusercontent.com/YangLang116/iFlutter/main/configs/config_live_template.png)