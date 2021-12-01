## プログラム名
3-summarize-by-grade.R
## 概要
VISITおよび有害事象のGRADEに関する頻度集計を行い、その結果をファイル出力する。  
同一の症例, VISIT, 有害事象において複数GRADEのオブザベーションが存在した場合は最悪の値のみ採用する。  
## 処理詳細
変数VISITNUM, FAOBJをキーとし、指定したGRADE毎、また指定したGRADEに該当する全てのオブザベーションに対する集計を行う。  
VISITNUM, USUBJID, FAOBJが同一のオブザベーションが複数存在した場合は、FAORRESが一番大きい値のオブザベーションのみ採用する。  
出力ファイルの並び順は変数VISITNUM昇順,　FAORRESの全オブザベーションでの出現回数降順（同一回数であれば順不同）,　GRADE昇順である。   
出力ファイルの例は下記リンクを参照のこと。  
[出力ファイル例](https://github.com/nnh/SDTM-Central-Monitoring/blob/master/TEST/temp/compare_summarize-by-grade.csv)  

## 前提条件
* 下記実行手順で設定したパス、ファイル名が存在すること。
* 入力ファイルが下記の条件を満たしていること。
  * 'USUBJID', 'FAOBJ', 'FAORRES', 'VISIT', 'VISITNUM'の変数を含んでいる。
  * 変数'VISIT'と'VISITNUM'が１対１の関係になっている。  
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
* kTargetGrade <- 集計対象のGRADEをベクトルで指定する。c(3, 4, 5)のように連続した値で指定する必要がある。  
* kPercentDigit <- 小数点以下の表示桁数を指定する。
