# Misleading Words in Japanese (gotcha-moment-4-me-jp)

このリポジトリは、日本語の単語における「初見殺し」（誤解されやすい語）のコレクションです。
初見で間違うような言葉や事柄を整理し、正しい理解を促すことを目的としています。

## Example

| Term | Common misunderstanding | Actual meaning |
|------|-------------------------|----------------|
| 小春日和 | 春の陽気 | 晩秋〜初冬の穏やかな晴れ |
| 破天荒 | 豪快で派手なさま | 前人未到のことを成し遂げること |

## Contributing

`words.json` に項目を追加して Pull Request を送ってください。
形式は以下の通りです。

```json
{
  "term": "単語",
  "common_misunderstanding": "よくある誤解",
  "actual_meaning": "本来の意味",
  "notes": "備考（任意）",
  "source": "出典（任意）"
}
```

## Data Structure

データは `words.json` で管理されています。
このJSONを利用してWebサイトやアプリなどで活用することができます。
