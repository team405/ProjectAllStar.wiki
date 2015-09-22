
## admin_user.csv
userID,password


## mobile_user.csv
userNumber,userName,password


## content.csv
userID,contentID,contentName


## question
フォルダを作る
* ユーザIDフォルダ(アルファベット,アドミンのユーザ名のこと)
  * コンテントIDフォルダ(数字,0から始まる)
    * starttimestamp.csv・・・管理から開始タイミングでクエスチョンIDとタイムスタンプ
    * answer.csv・・・モバイルから次々とユーザNumber、回答Number、タイムスタンプだけがaddされていく
    * クエスチョンIDフォルダ(数字)
      * config.ini・・・この中に、preKind:string,quesKind:string,quesSec,ansText1,ansText2,ansText3,ansText4,correctID
      * 0.jpg・・・前説画像用。
      * 1.jpg・・・テキスト問題の時は1.txt。
      * 2.jpg
      * 3.jpg
      * 4.jpg


* userID…管理者のユーザ名
* contentID…0から始まるコンテンツID
* questionID…0から始まるコンテンツ内で一意な問題番号
* 
* 
* preKind…前説種別→config.iniに存在…picture,text,movie,sound
* preText…前説のテキスト→config.iniに存在…前説種別がpictureとtextの時にこれを使う
* pre.jpg…前説の画像→クエスチョンIDフォルダの配下にファイルとして存在。前説種別がpictureの時はこれが存在する。textの時は使わないし存在しない。
* 
* quesText…問題文→…picture,text,movieのどの場合でも使う。config.iniに存在
* choiceKind…選択肢種別→…picture,text,movieのどれか。config.iniに存在
* choiceText0～choiceText3…選択肢1～4テキスト→…textの時のみに使う。config.iniに存在
* choicePic0.jpg～choicePic3.jpg…選択肢1～4画像→…クエスチョンIDフォルダの配下にファイルとして存在。問題種別がpictureの時はこれが存在する。textの時は使わないし存在しない。
* 
* quesSec…秒数→…config.iniに存在
* 
* ansText0～ansText3…回答1～4テキスト→問題種別がpicture、textでも使う。config.iniに存在
* ansSum…回答者数1～4数字テキスト→問題種別がpicture、textでも使う。存在しない。毎回starttimestampとanswerから計算する
* correctNumber…正解番号→問題種別がpicture、textでも使う。config.iniに存在
* 
* 
* [config.ini]
* {
* 	"preKind":"picture",
* 	"preText":"以下の画像をご覧ください",
* 	"quesText":"こじけんはどれでしょう",
* 	"choiceKind":"text",
* 	"choiceText":["こしけん","こずけん","こじけん","こしけん"],
* 	"quesSec":10,
* 	"ansText":["","","",,""],
* 	"correctNumber":2
* }

