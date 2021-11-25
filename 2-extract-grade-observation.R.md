# 2-extract-grade-observation.R
## 概要
入力ファイルから指定した条件（指定した変数名==指定した文字列）に合致したオブザベーションを抽出し、その結果をファイル出力する。  
出力ファイルに出力する変数は下記のとおりである。
* USUBJID
* FAOBJ
* FAORRES
* VISIT
* VISITNUM
## 前提条件
* 下記実行手順で設定したパス、ファイル名が存在すること。
* 入力ファイルが下記の条件を満たしていること。
  * 抽出条件に指定する変数名及び'USUBJID', 'FAOBJ', 'FAORRES', 'VISIT', 'VISITNUM'の変数を含んでいる。
  * ファイルの形式がCSVファイルである。
## 実行手順
* 2-extract-grade-observation.Rを開き、入出力パス、ファイル名、条件を適宜変更して実行する。  
![img](https://user-images.githubusercontent.com/24307469/143329014-82cdce9d-cba6-47c4-9d28-af1356b4faeb.png)  
* kInputDirPath:入力ファイルの絶対パス
* kInputFileName:入力ファイルのファイル名
* kOutputDirPath:ファイル出力先の絶対パス
* kOutputFileName:出力ファイルのファイル名（指定しない場合はkInputDirPathと同じ場所を参照する）
* kCriteriaVariable:抽出条件に指定する変数名
* kGradeCriteria:抽出条件に指定する文字列