# サーバ要件 -管理用
## ランキング表示
```
各問題ごとのランキング上位20名を表示する
```
* スライド→サーバ
* rank.php
* 引数: {ユーザID,コンテンツID,出題番号}
* 引数: `{userID:string,contentID:number,quesID:number}`quesIDは0から
* 戻り値: {[ユーザID,ユーザ名,回答時間]}
* 戻り値: `{rank[{userID:number,userName:string,ansSec:number}:object]:array,result:bool,resultdesc:string}:object`

## 総合ランキング表示
```
総合ランキングを表示する
```
* スライド→サーバ
* allrank.php
* 引数: `{userID:string,contentID:number}`
* 戻り値: {[ユーザID,ユーザ名,正解数,正解回答時間合計]}
* 戻り値: `{allrank[{userID:number,userName:string,correctSum:number,ansSecSum:number}:object]:array,result:bool,resultdesc:string}:object`
* 　

## 出題
```
問題情報を１問ごとに取得する
```
* スライド→サーバ
* ques.php
* 引数: {出題番号}
* 引数: `{userID:string,contentID:number,quesID:number}`
* 戻り値: {前説種別,前説パス(テキストのみの時はダミー),前説テキストパス,出題種別,出題パス,問題文パス,秒数}
* 戻り値: `{preKind:string,preText:string,quesText:string,choiceKind:string,choiceText:array[4]<string>,quesSec:number,result:bool,resultdesc:string}:object`
※前説が画像の時は、パスはjavascript側で生成する。問題が画像の時は、選択肢1～4はなにも入らない
※パターンとしては以下
    1.動画+テキスト→4択
    2.音楽+テキスト→4択
    3.画像+テキスト→4択
    4.テキスト+テキスト→4択

※問題種別…movie,intro,picture,text

## 開始
```
問題を開始した時刻をquestionテーブルに登録する
```
* スライド→サーバ
* start.php
* 引数: {出題番号}
* 引数: `{userID:string,contentID:number,quesID:number}`
* 戻り値: {ok or ng}
* 戻り値: `{result:bool,resultDesc:string}:object`

## 正解
```
正解の番号と回答者数を表示する（キーボードで［1−4］を入力した場合、入力した番号が正解になる）
```
* ans.php
* スライド→サーバ
* 引数: {出題番号}
* 引数: `{userID:string,contentID:number,quesID:number}`
* 戻り値: {正解番号,[テキスト,テキスト,テキスト,テキスト],[人数,人数,人数,人数]}
* 戻り値: `{correctID:number,ansText:array<string>,ansSum:array<number>,result:bool,resultdesc:string}:object`
* ※テキストに何も入ってない場合は表示しない

## 管理ログイン
```
PC用画面のログイン
```
* login_a.php
* 引数: `{userID:string,password:string}`
* 戻り値: `{result:bool,resultdesc:string}:object`

## コンテンツ登録
```
コンテンツ登録用（タイトルに利用する表紙をアップロードし、保存する）
```
* content_creatre.php
* 引数：`{quesID:number,preKind:string,prePath:string,preTextPath:string,quesKind:string,quesPath:string,quesTextPath:string,quesSec:number,ansText:array<string>,correctID:number}`
* 戻り値: `{result:bool,resultdesc:string}:object`

## 問題登録（問題更新）
```
問題情報を登録／更新する（$updKind="create"の場合は追加、それ以外は修正）
```
* ques_create.php
* 引数：`{demo:number,preKind:string,preText:string,prePic:file,preIntro:file,preMovie:file,quesText:string,choiceKind:string,choiceText1:string,choiceText2:string,choiceText3:string,choiceText4:string,quesSec:number,choicePic1:file,choicePic2:string,choicePic3:file,choicePic4:file,ansText1:string,ansText2:string,ansText3:string,ansText4:string,correctNum:number,contentid:number,quesid:number}`
* 戻り値: `{result:bool,resultdesc:string}:object`

## マイページ
```
マイページに表示するコンテンツ情報を登録する
```
* mypage.php
* 引数：`{userID:string}`
* 戻り値：`{result:bool,resultdesc:string,contents:array<object>{contentID:number,contentName:string,quesSum:number}}:object`
* ※{"result":true,"resultdesc":"","contents":[{"contentID":0,"contentName":"イベント1"},{"contentID":1,"contentName":"イベント2"},{"contentID":2,"contentName":"イベント3"}]}

## 新規ユーザ登録
```
PC用のユーザを登録する
```
* register_a.php
* 引数：`{userID,password}`
* 戻り値：`{result:bool,resultdesc:string}:object`

## ログイン済みユーザ表示
```
smaqログインのお願い的なページに表示するログイン済みユーザ情報を出力する
```
* viewuser.php
* 引数：`{contentID}`
* 戻り値：`{user[{mobileName:string}:object]:array,result:bool,resultdesc:string}:object`

# -モバイル用

## モバイルログイン
* login_m.php
* 引数: {ユーザ名}
* 引数: `{userName:string,password:string}`
* 戻り値: {ok or ng,ユーザID}}
* 戻り値: `{userNumber:number,result:bool,resultdesc:string}:object`
   ★ユーザ名が既に存在する場合はresultにてfalseを返す。

## 回答送信
* モバイル→サーバ
* choice.php
* 引数: {ユーザID,コンテンツID,回答}
* 引数: `{userNumber:number,コンテンツID,choice:Number}`
* 戻り値: `{result:bool,resultdesc:string}:object`
