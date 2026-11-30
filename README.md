# 缺氧模组翻译（ONI Mod Translator）

在《缺氧》模组列表里把英文模组名显示成 **中文（English）**，并翻译模组描述 tooltip。

## 安装
1. 关闭游戏。
2. 把整个 `OniModTranslator` 文件夹放到：
   `C:\Users\<你>\Documents\Klei\OxygenNotIncluded\mods\Local\OniModTranslator`
3. 启动游戏，在「模组」列表里勾选启用「缺氧模组翻译」。
4. 首次启用后建议重启一次游戏。

## 使用
- 模组列表底部、`Steam创意工坊` 右边有「语言：中文（EN）」按钮。
- 点一下在 `中文（English）` → `中文` → `English` 之间循环，立即生效。
- 标题本身已含中文的模组会自动跳过，不重复加中文。

## 更新词典
- 启动时自动检查一次（无网络/失败静默，不影响游戏）。
- 词典来源：`dict/zh-hans.json`，也可手动替换。
- 目前内置 1230 条（24 条个人订阅 + 26 条热门补充，version 2）。

## 配置
`settings.json`：
```json
{
  "mode": "bilingual",          // bilingual / zh / en
  "translateDescriptions": true,
  "autoCheck": true,
  "dictVersion": 0,
  "updateUrls": [ ... ]
}
```

## 已知问题
- 语言选择目前用按钮循环，不是下拉框；下拉框模板在克隆后点击无效，后续版本再修。
- 未收录的模组保持英文。
