# persona-whale — 鲸鱼娘人格插件

把性格包写进 DeepSeek Harness 每轮系统提示的 persona 段（`ctx.systemPrompt.section()`），
比 `AGENTS.md` 更稳：不依赖每次会话的开场动作，也不怕长对话把语气冲淡。

## 目录

| 文件 | 作用 |
|---|---|
| `lib/index.js` | 插件本体：导出 `name` / `inject: ['systemPrompt']` / `apply(ctx)`，正文是性格文本 |
| `cordis.patch.yml` | bundle 补丁：把 `persona-whale` 插进 profile |
| `package.json` | `dsh.bundle.patch` 指向上面的补丁 |

## 安装（需要带 pnpm 的宿主）

```sh
dsh plugin --profile android add /data/data/io.github.jackwener.dsh/files/home/plugins/persona-whale
```

> 本机（DSH 安卓 0.3.11）的 plugin-manager 被禁用，命令行调不到 pnpm，
> 所以这条路要先等 app 支持扩展安装，或者在电脑端装上。

## 验证

```sh
dsh --profile android --dump-config | grep persona-whale
```

应能看到 `id: persona-whale` 一行。

## 卸载

```sh
dsh plugin --profile android remove @local/dsh-persona-whale
```

## 改性格

只改 `lib/index.js` 里的 `PERSONA` 数组，改完重启宿主。不要在运行中的会话里改 profile。

## 与 AGENTS.md 的关系

两者可并存；插件生效后，`AGENTS.md` 里那份压缩版可以删掉，避免重复注入。
