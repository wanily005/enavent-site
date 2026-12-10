# enavent-site

`enavent.com` 的静态官网（GitHub Pages）。

## 部署到 GitHub Pages

1. 在 GitHub 新建一个 **public** 空仓库（建议命名 `enavent-site`，不要勾选 README）。
2. 在本目录执行：

   ```bash
   git remote add origin https://github.com/<你的用户名>/enavent-site.git
   git push -u origin main
   ```

3. 仓库 **Settings → Pages**：
   - Source 选 **Deploy from a branch**
   - Branch 选 `main`，目录选 `/ (root)`，保存
4. 同一页面 **Custom domain** 填 `enavent.com`，保存（会自动生成 CNAME 文件，本仓库已带）。
5. DNS 生效后勾选 **Enforce HTTPS**。

## 阿里云云解析 DNS 记录

> 注意：**不要给根域名 `@` 加 CNAME**（会与现有 MX 冲突，导致邮箱失效）。根域名用 A / AAAA 记录。

| 主机记录 | 类型 | 记录值 |
|---|---|---|
| `@` | A | `185.199.108.153` |
| `@` | A | `185.199.109.153` |
| `@` | A | `185.199.110.153` |
| `@` | A | `185.199.111.153` |
| `@` | AAAA | `2606:50c0:8000::153` |
| `@` | AAAA | `2606:50c0:8001::153` |
| `@` | AAAA | `2606:50c0:8002::153` |
| `@` | AAAA | `2606:50c0:8003::153` |
| `www` | CNAME | `<你的用户名>.github.io` |

**保持不动**（邮件继续可用）：

| 主机记录 | 类型 | 记录值 |
|---|---|---|
| `@` | MX | `mx1.improvmx.com`（优先级 10） |
| `@` | MX | `mx2.improvmx.com`（优先级 20） |
| `@` | TXT | `v=spf1 include:spf.improvmx.com -all` |

GitHub 若提示验证域名，按提示添加一条 TXT：

```
_github-pages-challenge-<你的用户名>  TXT  <GitHub 给出的值>
```

## 上线后检查

- `https://enavent.com` 和 `https://www.enavent.com` 都应能打开（www 会自动跳转到根域名）。
- HTTPS 证书由 GitHub 自动签发，DNS 生效后可能需要几分钟到 24 小时。
- 邮件：发一封测试邮件到 `contact@enavent.com`，确认 ImprovMX 转发正常；若没有配置该别名，请在 ImprovMX 后台添加，或修改页面上的邮箱。
