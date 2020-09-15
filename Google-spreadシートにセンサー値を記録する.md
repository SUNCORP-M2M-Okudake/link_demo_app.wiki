>  IFTTTの設定This(コレが起きたら)

まずはデモアプリからの入り口、Webhooksを設定しましょう！<br>
先に紹介したデモアプリがデータを送る先になるWebhooksを設定してみます。<br>

右上のメニューからCreateを選びます（IFTTTを既に使っている場合はCreateからAppletsを選びます。）<br>
<img src="https://user-images.githubusercontent.com/69129414/93188300-c9fc1380-f77b-11ea-82ff-c2a154abed84.jpg" width="50%">
 
Thisをクリックします。<br>
(IFTTTは画面上のデザインぽく表示している部分をクリックするパターンが多いです)<br>
<img src="https://user-images.githubusercontent.com/69129414/93188305-cbc5d700-f77b-11ea-921f-152f479c565b.jpg" width="50%"> 
 
This（コレが起きたら）のコレを選びます。ここではWebhooksですね。<br>
いっぱい選択肢があるので検索窓にwebと入れます。<br>
<img src="https://user-images.githubusercontent.com/69129414/93188310-cd8f9a80-f77b-11ea-97d6-e28586bbd30f.jpg" width="50%">

候補が絞られるので、Webhooksをクリック<br>
<img src="https://user-images.githubusercontent.com/69129414/93188320-cff1f480-f77b-11ea-8f93-413e6f944f4e.jpg" width="30%">
 

表示された説明パネルをクリックすると設定ができます。<br>
<img src="https://user-images.githubusercontent.com/69129414/93188329-d1bbb800-f77b-11ea-82c8-2639da8dd771.jpg" width="50%">
 
イベント名を入れるよう指示されるので、適当（テキトーじゃないですよ）な名前を付けます。この名前は後でデモアプリで必要なのでメモしておいてくださいね。<br>
ここでは仮に"Linking_record”としました。<br>
<img src="https://user-images.githubusercontent.com/69129414/93188348-d54f3f00-f77b-11ea-960a-5dc5740009fb.jpg" width="30%"><br>
入力したら、Create triggerをクリックします。<br>
これで、This（コレが起きたら）の設定は完了です。<br>

> IFTTTの設定That(アレをする)

続いてThat（アレをする）を設定します。<br>
Thatをクリックして次に進んでください。<br>
<img src="https://user-images.githubusercontent.com/69129414/93188352-d7190280-f77b-11ea-808d-0b406877b7b6.jpg" width="50%">

検索窓にgoogleと入れて絞り込みしてから、Google Sheetsを選択します。<br>
<img src="https://user-images.githubusercontent.com/69129414/93188367-da13f300-f77b-11ea-90f2-b0897f2a5262.jpg" width="50%"> 

Connectをクリックすると、Google Appsのサービスに接続するために別ウィンドウが開いてGoogleのアカウントを聞いてきますので入力します。<br>
<img src="https://user-images.githubusercontent.com/69129414/93188375-dd0ee380-f77b-11ea-9922-0cba7029c698.jpg" width="30%">
 
スプレッドシートに対して何をするのかを選択します。<br>
記録していくのでAdd row to spreadsheetを選択します。<br>
<img src="https://user-images.githubusercontent.com/69129414/93188384-ded8a700-f77b-11ea-9c28-d38ad81c048a.jpg" width="50%">
 
記録する内容の設定をします。<br>
<img src="https://user-images.githubusercontent.com/69129414/93188390-e13b0100-f77b-11ea-90f4-4f50a2fbfd60.jpg" width="30%"><br>
Create Actionをクリックします。<br>
次の画面では確認なのでFinishをクリックすれば完成です。<br>

> Android用デモアプリ(link_demo_app)の設定

Webhooksへアクセスする際のKeyを確認します。<br>
home 画面に先ほど作成したアプレット(レシピ)があるので、これをクリックします。<br>
<img src="https://user-images.githubusercontent.com/69129414/93188401-e39d5b00-f77b-11ea-8139-0fb4a76799fa.jpg" width="20%">

Webhooksの設定を確認するので、Webhooksのアイコンをクリックします。<br>
<img src="https://user-images.githubusercontent.com/69129414/93188405-e5671e80-f77b-11ea-8c39-cde08c99e854.jpg" width="20%">
 
設定を見るため、Settingsをクリック<br>
<img src="https://user-images.githubusercontent.com/69129414/93188416-e730e200-f77b-11ea-9123-fc11314538df.jpg" width="30%">
 
URL の末尾にある英数字文字列がKeyになります。<br>
<img src="https://user-images.githubusercontent.com/69129414/93188423-e8faa580-f77b-11ea-8f88-94c3ce9fcd32.jpg" width="30%"> 

アプリ側のIFTTT設定を開き、先程確認したKeyをKeyに、メモしておいたイベント名をEventに設定してください。<br>
<img src="https://user-images.githubusercontent.com/69129414/93188432-ebf59600-f77b-11ea-8189-9f036d9421d0.jpg" width="30%">

<img src="https://user-images.githubusercontent.com/69129414/93188439-edbf5980-f77b-11ea-8a65-56103066cbb6.jpg" width="30%">

トップ画面に戻り、接続したいおくだけセンサーリンクを選択してください。<br>
<img src="https://user-images.githubusercontent.com/69129414/93188452-f0ba4a00-f77b-11ea-8a18-73effb8a1940.jpg" width="30%">
 
おくだけセンサーリンクとIFTTTに接続します。<br>
<img src="https://user-images.githubusercontent.com/69129414/93188462-f31ca400-f77b-11ea-8f24-3a9f277a8582.jpg" width="30%">
 
赤枠部分の2カ所をタップしてONにします。<br>
<img src="https://user-images.githubusercontent.com/69129414/93188473-f57efe00-f77b-11ea-8db4-9939a1ee3caf.jpg" width="10%"> 

> Googleスプレッドシートにおくだけセンサー リンクのデータが到達を確認！

暫くするとスプレッドシートに取得したセンサデータが追記されていくのが確認できると思います。<br>
<img src="https://user-images.githubusercontent.com/69129414/93188476-f6b02b00-f77b-11ea-8ecf-2671a15edcde.jpg" width="50%">

うまくいかないなぁ~という場合、KeyとEventが間違っていないか、よ～く確認してみてください。<br>
