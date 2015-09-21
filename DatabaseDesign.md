
## admin_user.csv
userID,password


## mobile_user.csv
userNumber,userName,password


## content.csv
userID,contentID,contentName


## question
フォルダを作る
* ユーザIDフォルダ(アルファベット)
  * コンテントIDフォルダ(数字)
    * starttimestamp.csv・・・管理から開始タイミングでクエスチョンIDとタイムスタンプ
    * answer.csv・・・モバイルから次々とユーザNumber、回答Number、タイムスタンプだけがaddされていく
    * クエスチョンIDフォルダ(数字)
      * config.ini・・・この中に、preKind:string,quesKind:string,correctID,quesSec,ansText1,ansText2,ansText3,ansText4
      * 0.jpg・・・前説画像用。
      * 1.jpg・・・テキスト問題の時は1.txt。
      * 2.jpg
      * 3.jpg
      * 4.jpg