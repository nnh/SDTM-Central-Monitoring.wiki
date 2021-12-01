# 4-output-docx.Rmd
## 概要
VISITおよび有害事象のGRADEに関する頻度集計結果を入力ファイルとしてWord形式のレポートを作成する。  
R studioで処理を実行する必要がある。  
レポート出力先は4-output-docx.Rmdと同じディレクトリ、レポート名は「4-output-docx.docx」となる。    
## 前提条件
* 入力ファイルが3-summarize-by-grade.Rを実行して出力されたファイルである。
## 実行手順
* R studioで4-output-docx.Rmdを開き、入力パス等を適宜変更して保存する。
![img](https://user-images.githubusercontent.com/24307469/143515738-0c02fce0-5d66-4a9e-b330-4efe87552590.png)
  * 2~4行目のtitle, author, date、２２〜25行目のheader1, header2, header3, test body:レポートに出力される情報。必要に応じて修正、削除を行う。
  * kInputDirPath:入力ファイルの絶対パス
  * kInputFileName:入力ファイルのファイル名
  * kOutputDirPath:現在未使用（設定しても反映されない）
  * kOutputFileName:現在未使用（設定しても反映されない）
* 「knit」をクリックする。  
  パッケージのインストールやアップデートを促された場合は、画面に従ってインストール、アップデートを行う。
![img](https://user-images.githubusercontent.com/24307469/143516534-a760fb2f-850a-4dba-bc06-f5da648a6b84.png)