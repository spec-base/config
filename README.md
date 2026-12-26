# @specbase/biome-config

三个 TypeScript 模板共用的 Biome 基础配置。React（`.jsx`、`.tsx`）和 HTML（`.html`、`.htm`）使用 120 列行宽，其他文件使用 100 列。使用两空格缩进和尾逗号。YAML（`.yaml`、`.yml`）使用双引号，JavaScript、TypeScript、JSX 和 CSS 使用单引号。普通语句末尾不加分号。启用 Markdown 格式化、推荐检查和导入排序。

## 在项目中使用

将此包作为开发依赖安装，项目自行安装兼容版本的 Biome。

```sh
pnpm add -D -E @specbase/biome-config@1.0.3 @biomejs/biome@2.6.11
```

在项目根配置中引用共享规则。框架、生成目录和特定检查规则由项目自行维护。

```json
{
  "$schema": "https://biomejs.dev/schemas/2.6.11/schema.json",
  "extends": ["@specbase/biome-config/biome"]
}
```

## 锁文件

Biome 跳过根目录和子目录中的依赖锁文件，包括 pnpm 的分支锁文件、`package-lock.json`、`npm-shrinkwrap.json`、`yarn.lock`、`bun.lock`、`bun.lockb` 和 `deno.lock`。锁文件仍由包管理器更新并通过 Git 提交。

项目自定义 `files.includes` 时，请将 `"..."` 放在数组首位，继承共享规则后再追加项目排除项。

## 发布前验证

运行 `npm pack`，在测试项目安装生成的压缩包，然后运行 `pnpm check`。检查 `npm publish --dry-run` 的文件清单与版本。修改共享规则后先在三个模板验证，再发布新版本。
