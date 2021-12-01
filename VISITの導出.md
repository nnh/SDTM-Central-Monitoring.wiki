## プログラム名 
1-get-visit.R
## 概要
VISITNUMをキーとしてファイルを左外部結合し、その結果をファイル出力する。  
## 前提条件
* 下記実行手順で設定したパス、ファイル名が存在すること。
* 結合ファイルの形式が下記の条件を満たしていること。
  * 左：'VISITNUM'列が存在するCSVファイル。
  * 右：'VISITNUM'及び'VISIT'列が存在するCSVファイル。
## 実行手順
* 1-get-visit.Rを開き、入出力パス、ファイル名を適宜変更して実行する。  
![img](https://user-images.githubusercontent.com/24307469/143151789-88322287-b5db-488b-9e86-ebe630f6521f.png)
* kInputDirPath:左ファイルの絶対パス
* kInputFileName:左ファイルのファイル名
* kExternalDirPath:右ファイルの絶対パス（指定しない場合はkInputDirPathと同じ場所を参照する）
* kExternalFileName:右ファイルのファイル名
* kOutputDirPath:ファイル出力先の絶対パス
* kOutputFileName:出力ファイルのファイル名（指定しない場合はkInputDirPathと同じ場所を参照する）