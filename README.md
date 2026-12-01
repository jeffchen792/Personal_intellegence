# Personal Intelligence

用 Markdown 保存可以跨工具使用的個人背景、決策原則和 taste。

| 檔案 | 用途 |
| --- | --- |
| `context.md` | 目前的背景、重點與限制 |
| `decision-policy.md` | 可重複使用的取捨原則 |
| `taste.md` | 設計、文字和資訊呈現偏好 |

`templates/` 提供可公開分享的範本。在新電腦上，可以執行以下指令建立本機副本。Git 會忽略 `personal/`。

```sh
mkdir -p personal
cp -n templates/*.md personal/
```

跨專案使用時，讓專案的 `AGENTS.md` 指向本機 `personal/` 中相關的文件。不同專案已定稿的色票、字體和元件規格可以放在各自的設計系統。
