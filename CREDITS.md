# クレジット（同梱した素材）

| 素材 | 作者・出どころ | ライセンス | 使いどころ |
| --- | --- | --- | --- |
| Noto Sans JP | Google（https://fonts.google.com/noto/specimen/Noto+Sans+JP） | SIL OFL 1.1（`Resources/Fonts/OFL-NotoSansJP.txt`） | 足りない字の受け皿 |
| Dela Gothic One | The Dela Gothic Project Authors（https://github.com/syakuzen/DelaGothic） | SIL OFL 1.1（`Resources/Fonts/OFL-DelaGothicOne.txt`） | 見出し・数字 |
| M PLUS Rounded 1c | The Rounded M+ Project Authors（https://fonts.google.com/specimen/M+PLUS+Rounded+1c） | SIL OFL 1.1（`Resources/Fonts/OFL-MPLUSRounded1c.txt`） | 本文・ボタン |

フォントは `tools/subset_font.py` で、コードに書いた字とかな・英数だけに切り出した改変版。

曲（`Resources/Music/*.wav`）と効果音（`Resources/Sfx/*.wav`。猫 9 匹の鳴き声・引っ掻き・固有スキル・倒れた・戻った）は外の素材を使わず、`tools/gen_music.py`・`tools/gen_sfx.py` とコードで作った自作（このプロジェクトのもの）。
