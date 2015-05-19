==============================================================================

# CellAnimeTool v1.0.0

  Copyright(C) Web Technology Corp. All rights reserved.

==============================================================================

## <a name="summary">概要  
- CellAnimeToolとは  
連番画像ファイルからSpriteStudioのアニメーションデータを作成するツールです。  
　  
連番画像ファイルをトリミングし１枚の画像にパッキングし、元画像をセルとして登録したssceを作成します。  
合わせて先頭フレームから順に画像を表示するssae、ssce、ssceを含んだsspjを作成します。  
　  
連番画像でレンダリングしたアニメーションをSpriteStudio上で表示させる事によって、アプリケーションで使用する際に表示部分をSS5Playerに統一する事で工数を減らす事が期待できます。  
また画像の更新タイミングなどの調整をSpriteStudio上でデザイナが行う事ができ、デザイナ内で作業を完結できるような効果も期待できます。  
  
- 免責事項  
本ソフトウェアはベータ版であり、動作検証、評価を目的として配布しているため、何らかの不具合が含まれている可能性があることをご了承いただいた上で、ご利用いただきますようお願い致します。  
予期しない不具合を含んでいる可能性がありますので、事前にデータのバックアップを取得するなど、ユーザー様の責任においてご利用ください。 ベータ版を利用することで発生したユーザー様の損害については、ウェブテクノロジは一切の責任を負いません。

## <a name="acquisition">取得方法
- リポジトリの Tools フォルダの下の CellAnimeTool.zip が実行ファイルのアーカイブです。  
 以下からダウンロードして下さい。  
  - Windows版  
 [ダウンロード](https://github.com/SpriteStudio/CellAnimeTool/blob/master/Tools/CellAnimeTool.zip?raw=true)  
  - Mac版  
 [ダウンロード](https://github.com/SpriteStudio/CellAnimeTool/blob/master/Tools/CellAnimeTool_Mac.zip?raw=true)  

## <a name="behavior">動作を確認している環境  
- 動作を確認しているOSのバージョン  
  Windows版	：7、8.1  
  Mac版		：10.9.4、10.9.5 、10.10.1

## <a name="procedure">使い方  
- １．CellAnimeToolを実行し使用するpng画像を登録します。  
  - 連番画像ファイル  
    アニメーションを作成する画像ファイルをリストに登録します。  
    登録したファイル名は自動でソートされるので、同じ名前で語尾に_000、_001等のパターン番号を付けて運用してください。  

  - リスト読み込みボタン  
    保存した連番画像ファイルのリストを読み込む事ができます。  

  - リスト保存ボタン  
    連番画像ファイルのリストを保存する事ができます。  

  - 選択した項目の削除ボタン  
    選択している連番画像ファイル名をリストから削除する事ができます。  

  - リストクリアボタン  
    連番画像ファイルに登録されているリストをすべて削除します。  

- ２．出力フォルダを選択します。  
  アニメーションデータを出力するフォルダを選択します。  

- ３．出力sspj名を入力します。  
  作成するSpriteStudioプロジェクト名を入力します。  
  拡張子を付けずに入力してください。

- ４．テクスチャ設定を行います。  
  - テクスチャの幅  
    統合したテクスチャの幅を設定します。  
    入りきらない場合はコンバート中にエラーが出力されます。  

  - テクスチャの高さ  
    統合したテクスチャの高さを設定します。  
    入りきらない場合はコンバート中にエラーが出力されます。  

  - png間の余白  
    テクスチャを配置する際の余白を設定します。  

  - キーフレーム間隔  
    アニメーションを更新する間隔を設定します。  
    1の場合は1フレーム後に2枚目の画像ファイルを表示します。  
    2の場合は2フレーム後に2枚目の画像ファイルを表示します。  
    アニメーション総フレーム数は　画像枚数×キーフレーム間隔　で決定されます。  

- ５．コンバートを開始します。  
コンバート開始ボタンを押します。  
コンバートが成功すると出力フォルダにsspj、ssce、ssaeが作成されます。  
sspjをSpriteStudioで開き編集してください。


- 設定の保存  
終了ボタンを押して終了する事で設定が保存されます。  
コンバータのフォルダに作成されるconfigファイルを削除すると設定が初期化されます。  


## <a name="note">ご注意  

- 連番画像ファイル名について  
  登録したpng名は自動でソートされますので同じ名前で末尾に_000、_001等パターン番号を付加して運用してください。


## <a name="inquiry">お問い合わせ

### <a href="https://github.com/SpriteStudio/CellAnimeTool/issues?labels=question" target="_blank">FAQ</a>

### <a name="report_issue_bug">不具合を報告する
1. <a href="https://github.com/SpriteStudio/CellAnimeTool/issues?labels=bug" target="_blank">こちら</a>で既に同じ内容の不具合が無いかご確認ください。  

1. 同じ内容の報告があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の報告がない場合
 - [New Issue]ボタンを押して新規作成します。
 - 概要を Title に記入し、
 - 詳細を Leave a comment に記入します。
  - 同じ欄に、ご利用の Photoshop のバージョンを記載
  - 同じ欄に、ご利用の OS のバージョンを記載
 - [Submit new issue] を押して完了です。

1. 再現データの添付が必要な場合
 - メール添付にて送付してください。
 - 宛て先はウェブテクノロジの専用アドレス `github-spritestudio@webtech.co.jp` になります。
 - <a href="mailto:github-spritestudio@webtech.co.jp?subject=[CellAnimeTool]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>
 - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
 - **※重要なデータを含んでいる場合は、添付ファイルを暗号化し、パスワードは別途お知らせください。**

### <a name="report_issue_question">質問を投稿する
1. <a href="https://github.com/SpriteStudio/CellAnimeTool/issues?labels=question" target="_blank">こちら</a>で既に同じ内容の質問が無いかご確認ください。  

1. 同じ内容の質問があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の質問がない場合
 - [New Issue]ボタンを押して新規作成します。
 - 概要を Title に記入し、
 - 詳細を Leave a comment に記入して、
 - [Submit new issue] を押して完了です。

### <a name="report_issue_request">要望を投稿する
1. <a href="https://github.com/SpriteStudio/CellAnimeTool/issues?labels=request" target="_blank">こちら</a>で既に同じ内容の要望が無いかご確認ください。  

1. 同じ内容の要望があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の要望がない場合
 - [New Issue]ボタンを押して新規作成します。
 - 概要を Title に記入し、
 - 詳細を Leave a comment に記入して、
 - [Submit new issue] を押して完了です。

==============================================================================

株式会社ウェブテクノロジ  
http://www.webtech.co.jp/  
Copyright(C) Web Technology Corp.  

==============================================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。