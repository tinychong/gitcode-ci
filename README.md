# gitcode-ci

给 **GitCode 上的仓**跑 GitHub Actions 的公共 CI 入口。动机很直接：

- GitCode 的 Actions 不如 GitHub 生态成熟，而 GitHub 托管 runner 是**公开仓免费不限量**；
- 但 GitHub runner **匿名拉不动 GitCode**（匿名 HTTPS 对海外 IP 返回 401，与仓库是否公开无关），
  所以需要一个只读 token 做认证 —— 这正好可以放在一个**公开仓**里：token 是 secret，日志里只会出现 `***`。

## 怎么用

1. 在 Settings → Secrets and variables → Actions 里配置 `GITCODE_RO_TOKEN`
   （GitCode 的只读 token 够用；不要用可写 token）。
2. Actions → **gitcode-ci** → Run workflow，填：

| 输入 | 必填 | 默认 | 说明 |
|:--|:--|:--|:--|
| `repo` | ✅ | — | GitCode 仓，形如 `owner/name` |
| `ref` | | `main` | 分支 / tag / commit |
| `build_cmd` | | `cjpm build` | 在仓根执行；留空则跳过 |
| `test_cmd` | | `cjpm test` | 仓根与每个 `extra_test_dirs` 里各跑一次；留空则跳过 |
| `extra_test_dirs` | | 空 | 额外测试子目录，空格分隔（如 `tests/llt tests/t2`） |

3. 跑完看 Job Summary：仓、ref、commit sha、两处测试的 `TOTAL / PASSED / FAILED` 都在里面；
   失败时日志作为 artifact 上传。

## 固定环境

| 项 | 值 |
|:--|:--|
| runner | `ubuntu-24.04`（x86_64），timeout 30 min |
| SDK | Cangjie **1.2.1**（官方直链 + sha256 校验 + `actions/cache`） |
| 依赖 | 无（仓内零依赖；被拉仓若声明 `path` 依赖会失败，需自行改成 registry 版本） |

## 边界

- **只读**：本仓不写回 GitCode，不做发布；产物（可选）走 workflow artifact。
- **私有 GitCode 仓**也能拉（token 有权限即可），但日志公开可见 —— 介意就把日志里的输出自己收敛。
- 公开仓的 standard runner 免费不限量；单次实测（tinybasic：3 源文件 + 10 单测 + 13 黑盒）**约 45s**。
- 不缓存被拉仓的 `target/`：跨仓缓存键难对齐，缓存 SDK 已占大头。

## 已验证的首次运行

`tinyfamily/tinybasic` @ `038ce7d` → build + 10 单测 + 13 黑盒全绿（见 Actions 历史）。
