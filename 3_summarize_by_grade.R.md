# 3-summarize-by-grade.R
## 概要
VISIT, 有害事象, GRADE毎の頻度集計を行い、その結果をファイル出力する。  
## 前提条件
* 下記実行手順で設定したパス、ファイル名が存在すること。
* 入力ファイルが下記の条件を満たしていること。
  * 'USUBJID', 'FAOBJ', 'FAORRES', 'VISIT', 'VISITNUM'の変数を含んでいる。
  * 変数FAOBJに有害事象の情報が格納されている。
  * 変数FAORRESにGRADEの値が格納されている。
  * ファイルの形式がCSVファイルである。
## 実行手順
* 3-summarize-by-grade.Rを開き、入出力パス、ファイル名、条件を適宜変更して実行する。  
![img](https://user-images.githubusercontent.com/24307469/143346096-1748d1d4-f85d-4ac0-8a28-e17406c89c44.png)  
* kInputDirPath:入力ファイルの絶対パス
* kInputFileName:入力ファイルのファイル名
* kOutputDirPath:ファイル出力先の絶対パス
* kOutputFileName:出力ファイルのファイル名（指定しない場合はkInputDirPathと同じ場所を参照する）
* kMinVisitnum:VISITNUMの範囲を指定する場合、最小の値を指定する。指定しない場合はNAを設定する。
* kMaxVisitnum:VISITNUMの範囲を指定する場合、最大の値を指定する。指定しない場合はNAを設定する。
* kExcludeVisitnum:集計対象外のVISITNUMを指定する場合、その値をベクトルで指定する。指定しない場合はc(NA)を設定する。
* kTargetGrade <- 集計対象のGRADEをベクトルで指定する。
* kPercentDigit <- 小数点以下の表示桁数を指定する。
