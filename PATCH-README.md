# AutoClaw 插件补丁：修复「添加新账号失败」的误导诊断与验证码放行漏洞

适用插件：`@magpie-community/opencode-autoclaw-auth@0.2.40`（magpie 社区 AutoClaw / 智谱插件）

## 背景：真正的失败原因

在 magpie 里给 AutoClaw (Zhipu) 添加新账号时，网页授权流程会失败。排查时很容易被上游返回的错误文案带偏：

```json
{ "code": 631002, "msg": "当前版本已停止服务，请前往官网下载最新版" }
```

实测这**不是**版本停用。`631002` 的真实语义是「**缺失风控验证**」（滑块未完成 / 回执过期）；另一常见码 `630014` 是「风控验证未通过」。上游 `msg` 是一层故意误导的「人话翻译」，直接透传会把人引向完全错误的方向。

用同一份真实滑块回执做 A/B 对照：插件当前请求头与所谓「官方新版头」（`X-Version: 2.2.0` / `X-Channel: official` / `X-Harness-Type: zcode`）**都返回 630014**，说明请求头不是根因，因此本补丁不改请求头，避免无依据地破坏现有账户。

## 本补丁修了什么

1. **错误码翻译**：新增 `AUTH_ERR_TEXT` / `authErrorText()`，把 631002 / 630014 / 631001 等上游码翻译成中文可执行提示，不再显示「版本已停止服务」这种误导文案。覆盖网页 OAuth 与国内短信登录两条失败路径。
2. **验证码回执必须真实上报才算通过**：
   - 旧版 `captchaVerifyCallback` 里无论 POST `/captcha` 成功还是失败，都把 `window.__acReceiptSent` 置为 `true`；现在只有服务端明确返回 `{ok:true}` 才算通过。
   - 旧版轮询超时后照样显示「滑块验证通过 ✓」并解锁「继续授权」，于是无回执请求打上游，必然触发 631002；现在改为**失败闭合**：显示「安全验证未完成」并给出「重试」按钮，按钮保持禁用。
   - 验证码组件加载失败时也提供「重试」按钮。
3. **外部浏览器兜底提示**：magpie 内嵌窗口若加载不了阿里云验证码，可把提示里的完整本地地址复制到系统浏览器（Edge/Chrome）完成验证，回调仍回到 magpie（本地服务只监听 127.0.0.1）。

## 文件

- `index.mjs` —— 已修补的完整文件，直接覆盖插件目录下的同名文件即可。
- `index.mjs.patch` —— unified diff，可用 `patch -p1 < index.mjs.patch` 应用。

## 安装

```bash
# 找到插件目录
PLUGIN="$HOME/.config/magpie/plugins/node_modules/@magpie-community/opencode-autoclaw-auth"
# 备份原文件
cp "$PLUGIN/index.mjs" "$PLUGIN/index.mjs.bak"
# 覆盖
cp index.mjs "$PLUGIN/index.mjs"
# 重启 magpie 后重试添加账号
```

Windows 用户直接用资源管理器复制 `index.mjs` 覆盖即可；覆盖前把原文件改名备份。

## 验证记录（2026-12-08，实机）

- `node --check index.mjs` 语法通过
- 无回执调用 `/open-auth` → `{"error":"获取授权页失败: 缺少风控验证（滑块未完成或回执已过期），请重新完成安全验证后再试"}` —— 不再出现「停止服务」字样
- 验证码超时页面状态 → `msg="安全验证未完成（超时/被拦截）..."`，`goBtn.disabled=true`，出现「重试」按钮 —— 失败闭合生效

## 注意

- 插件升级（`magpie plugin update` / `plugin add ...@latest`）会覆盖本补丁，需要重新应用。
- 若滑块验证本身被网络/广告拦截或风控拦住，本补丁不会绕过风控，只会给出正确诊断与重试入口；必要时换用「粘贴 accessToken 登录」方式。
