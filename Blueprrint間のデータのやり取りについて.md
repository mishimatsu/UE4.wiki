Blueprint間で、データをやりとりについて

Level Blueprintとデータのやりとりするには、どうしたらいいかという質問などを目にすることがあります。<br>
なんのために、Level Blueprintとデータのやり取りをしたいのか？<br>
どうすればデータのやり取りを行えるのか？<br>

という、疑問に答えていきたいと思います。<br>
<br>

現在、自分が作っているS.C.E.(Working Title)では、どのようにデータの管理及びデータのやり取りを行っているかを説明したいと主ます。<br>
これは、自分がやっているやりかたであり、他にもやりかたはあります。<br>
自分が作りたいゲームの規模にあったものを選択するよいでしょう。<br>
<br>
<br>
<br>
現在、作成しているS.C.E.について、簡単に説明します。
![](https://dl.dropboxusercontent.com/u/44243051/UE4/GameState/GameState004.png)

ゲームの内容は、時間内に、設定されたゴールを目指すというものです。<br>
ステージ内には、ボーナスアイテムがあり、取ると得点になります。<br>
そのステージで、より多くの得点を稼ぐ方法を発見していくことがこのゲームの醍醐味になります。<br>
<br>
<br>
このゲームには、得点、残り時間を管理する必要があり、このデータ例にしてをどのように管理しているかを説明したいと思います。

Blueprintの相関図
![](https://dl.dropboxusercontent.com/u/44243051/UE4/GameState/GameState007.png)<br>
[相関図SVGファイル](https://dl.dropboxusercontent.com/u/44243051/UE4/GameState/BluprintChart.svg)

概略図ですが、これがこのゲームで行っている各Blueprintの相関図になります。<br>
ゲーム中のデータは、すべてGameStateに集約されます。<br>
レベルをまたぐデータのやりとには、GameInstanceを介して行っています。<br>
<br>
<br>

Q.得点、残り時間は、どこで管理しているのか？<br>
A.GameStateを継承したmyGameStateというBlueprintで管理しています。<br>
<br>
myGameStateの作り方<br>
コンテンツブラウザから右クリックで、ブループリントを選択。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/GameState/GameState002.png)<br>
<br>
親クラスにGameStateを選択します。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/GameState/GameState001.png)<br>
<br>
作成したBlueprintに、管理したいデータを変数を追加します。<br>
点数を管理するScore、残り時間を管理するTimeなどを追加してます。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/GameState/GameState000.png)<br>
メニューのブループリントのプロップをクリックするとBlueprintの詳細を確認することができます。
親クラスがGameStateになっていることが確認できると思います。<br>
<br>
<br>
<br>

Q.作成したmyGameStateのBlueprintと別のBlueprintからデータをやりとりするにはどうすればいいのか？<br>
A.GetGameStateで、GameStateを取得することができます。<br>
このGameStateは、myGameStateになります。<br>
変数にアクセスするためには、Castが必要になります。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/GameState/GameState003.png)<br>
<br>
myGameStateへCastに成功すると、myGameStateのBlueprintへアクセすることが可能です。<br>
この例では、Castに成功したら得点を加算するという処理を行っています。<br>
<br>
<br>
myGameStateから現在のスコアを取得して、HUDに表示しています。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/GameState/GameState004.png)<br>
<br>
BeginPlayで、myGameStateを変数に設定しています。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/GameState/GameState005.png)<br>
<br>
これは、HUDの更新のたびにGameStateを取得して、Castする手間を軽減しているためです。<br>
<br>
<br>
<br>

Q.myGameStateのCastに失敗するんだけど？<br>
A.ワールド設定で、GameStateからmyGameStateへ変更していないのが原因だと思います。<br>
ワールド設定を確認して、作成したmyGameStateへ変更してください。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/GameState/GameState006.png)<br>
<br>
<br>
<br>

Q.なぜ、Level Blueprintで管理しないのですか？<br>
A.ステージが複数ある場合には、Level Blueprintで管理することが難しくなります。<br>
これは、同様の処理をステージの数だけ作成することになるためです。<br>
ステージの共通の処理に関しては、myGameStateに記述しておくことで、Level Blueprintは、初期設定などのステージ特有の処理だけを記述するだけですみます。<br>
<br>
<br>
<br>

Q.Levelをまたぐ際のデータの受け渡しは、どうするのか？<br>
A.GameInstanceを継承したmyGameInstanceで行います。<br>
GameInstanceは、アプリケーションが終了するまで、データを保持しておくことが可能です。<br>
[Get Game Instance](https://docs.unrealengine.com/latest/INT/BlueprintAPI/Game/GetGameInstance/index.html)
<br>
<br>
<br>

Q.ハイスコアなどのアプリケーションが終了してもデータを保持しておきたいデータのセーブは、どうするのか？<br>
A.Save Game to Slotを使って、データをファイルへセーブすることができます。<br>
データのロードセーブを行うためには、SaveGameを作成する必要があります。<br>
Create Save Game Objectで、SaveGameを作成することができます。<br>
ロードには、Load Game from Slotを使います。<br>
<br>
[Save Game to Slot](https://docs.unrealengine.com/latest/INT/BlueprintAPI/Game/SaveGametoSlot/index.html)<br>
[Create Save Game Object](https://docs.unrealengine.com/latest/INT/BlueprintAPI/Game/CreateSaveGameObject/index.html)<br>
[Load Game from Slot](https://docs.unrealengine.com/latest/INT/BlueprintAPI/Game/LoadGamefromSlot/index.html)<br>
<br>
<br>
<br>
更新履歴<br>
2015/03/06<br>
Blueprintの相関図を更新しました。<br>
Blueprint相関図のSVGファイルへのリンクを追加しました。<br>