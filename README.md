# @specbase/config

按工具入口提供共享工程配置。

## Biome

React（`.jsx`、`.tsx`）和 HTML（`.html`、`.htm`）使用 120 列行宽，其他文件使用 100 列。启用 HTML 实验性完整支持，并缩进内嵌的 script 和 style 内容。使用两空格缩进和尾逗号。YAML（`.yaml`、`.yml`）使用双引号，JavaScript、TypeScript、JSX 和 CSS 使用单引号。箭头函数的参数始终使用圆括号，例如 `(item) => item.id`。普通语句末尾不加分号。启用 Markdown 格式化、推荐检查和导入排序。

## 通用检查

条件和循环语句必须使用大括号（`useBlockStatements`）。以下八项检查也作为错误处理。

- 数组和集合用法：`noArrayMethodsOnArguments`、`noUninvokedArrayCallback`、`noCollectionBracketAccess`
- 比较和数值运算：`noConstantComparisons`、`noErasingOperation`、`noNumberArgumentOutOfRange`
- 重复导出和相邻分支：`noDuplicateExports`、`noDuplicateIfBranches`

同一函数混用有值和无值返回时，`noMixedReturns` 会发出警告。

## 在项目中使用

将此包作为开发依赖安装，项目自行安装兼容版本的 Biome。

```sh
pnpm add -D -E @specbase/config@1.2.0 @biomejs/biome@2.6.11
```

在项目根配置中引用共享规则。框架、生成目录和特定检查规则由项目自行维护。

```json
{
  "$schema": "https://biomejs.dev/schemas/2.6.11/schema.json",
  "extends": ["@specbase/config/biome"]
}
```

## 锁文件

Biome 跳过根目录和子目录中的依赖锁文件，包括 pnpm 的分支锁文件、`package-lock.json`、`npm-shrinkwrap.json`、`yarn.lock`、`bun.lock`、`bun.lockb` 和 `deno.lock`。锁文件仍由包管理器更新并通过 Git 提交。

项目自定义 `files.includes` 时，请将 `"..."` 放在数组首位，继承共享规则后再追加项目排除项。

## 发布前验证

运行 `npm pack`，在测试项目安装生成的压缩包，然后运行 `pnpm check`。检查 `npm publish --dry-run` 的文件清单与版本。修改共享规则后先在三个模板验证，再发布新版本。
