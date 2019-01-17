# アプリごとにキーバインドを変更する方法

Karabinerインストール後 `~/.config/karabiner/assets/complex_modifications/piyo.json` に下記のような設定を追記する

※下記ではiTerm2以外の場合はleft_command、iTerm2の場合はleft_ctrlに変換している  
※bundle_identifiersの値はkarabiner-EventViewerを起動して検索対象のアプリに切り替えれば「Frontmost Application」に出力される

```json
{
    "title": "change caps lock",
    "rules": [
        {
            "description": "caps lock to left_command",
            "manipulators": [
                {
                    "conditions": [
                        {
                            "bundle_identifiers": [
                                "^com\\.googlecode\\.iterm2$"
                            ],
                            "type": "frontmost_application_unless"
                        }
                    ],
                    "from": {
                        "key_code": "caps_lock",
                        "modifiers": {
                            "optional": [
                                "any"
                            ]
                        }
                    },
                    "to": [
                        {
                            "key_code": "left_command"
                        }
                    ],
                    "type": "basic"
                }
            ]
        },
        {
            "description": "caps lock to left_control",
            "manipulators": [
                {
                    "conditions": [
                        {
                            "bundle_identifiers": [
                                "^com\\.googlecode\\.iterm2$"
                            ],
                            "type": "frontmost_application_if"
                        }
                    ],
                    "from": {
                        "key_code": "caps_lock",
                        "modifiers": {
                            "optional": [
                                "any"
                            ]
                        }
                    },
                    "to": [
                        {
                            "key_code": "left_control"
                        }
                    ],
                    "type": "basic"
                }
            ]
        }
    ]
}

```
上記の追加後、Karabiner-Elementsの `Complex Modifications` の `Add rule` から適用できる

## 参考リンク
* [karabiner.json Reference Manual - Karabiner - Software for macOS](https://pqrs.org/osx/karabiner/json.html)
    * 公式ドキュメント
* [Karabiner-Elementsの設定項目をまとめました - Qiita](https://qiita.com/s-show/items/a1fd228b04801477729c)
    * 日本語で丁寧に書いてある