# blog-template

ブログのテンプレート一式（テンプレート・CSS・ヘルパー関数と、それらに結びついた設定）。
原稿のリポジトリとは別に管理し、原稿側の `blog.json` の `template_source` から参照する。

```json
{ "template_source": { "github": { "owner": "<所有者>", "repo": "<このリポジトリ名>", "branch": "main" } } }
```

## 構成

| パス | 内容 |
|---|---|
| `template/` | HTML・XML のテンプレート |
| `css/` | スタイルシート |
| `helper/` | ヘルパー関数 |
| `blog.json` | テンプレートに結びついた設定（同じ項目が原稿側にあれば、原稿側が優先される） |

原稿側で `src/` の下に同名のファイルがあると、そちらが優先される。
