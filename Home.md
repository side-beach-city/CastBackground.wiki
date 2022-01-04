ここではCastBackgroundの運用に関わるノウハウを記述していきます。

## 表示できない・表示に制約が生じるページ一覧

以下ページをご覧ください。

- [表示できないサイト一覧](https://github.com/side-beach-city/CastBackground/wiki/%E8%A1%A8%E7%A4%BA%E3%81%A7%E3%81%8D%E3%81%AA%E3%81%84%E3%82%B5%E3%82%A4%E3%83%88%E4%B8%80%E8%A6%A7)

## Cookieでログイン情報を管理しているサイトについて

ログイン情報が保管されないためいつまでもログインができない。

SameSite Cookie対応のためこちらでの処理は不可。

ただし、サイトによってはLocal Storageを使ってログイン情報を保存しているのか、保存可能なサイトもある。

一度ログイン試行してみて入れなかったら諦めるくらいで良いかと。

## X-FrameOptionsヘッダが設定されたWebサイトを読み込む

CastBackgroundは、URLを読み込む際、Webサイトをiframeで読み込みます。

そのため、X-FrameOptionsヘッダでフレーム内での読み込みが制限されているサイトをCastBackgroundで読み込むことはできません(代表的なサイトでは、Googleサービスや一部ブログサービスによって提供されているサイトなどが該当します)。

この場合、Chrome拡張でX-FrameOptionsヘッダを削除することで、読み込みが可能です。ブラウザのセキュリティリスクを上げてしまう場合もあるため、配信用に別のブラウザプロファイルを作成し、それを使用することをお勧めします。

* [Ignore X\-Frame headers \- Chrome ウェブストア](https://chrome.google.com/webstore/detail/ignore-x-frame-headers/gleekbfjekiniecknbkamfmkohkpodhe)
