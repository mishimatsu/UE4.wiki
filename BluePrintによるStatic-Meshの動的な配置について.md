複数のStatic Meshを規則正しく並べたいことなどがあると思います。<br>
数が少ないものであれば、手でその都度並べていけば良いですが、スタジアムの観客席など、並べる数が多い場合や仕様変更で並べ替えが発生した場合には、対応がかなり大変になります。<br>
そこで、BluePrintを使った動的なStatic Mesh配置に解説したいと思います。<br>
<br>
配置する**開始位置**、**終了位置**、**個数**を設定するだけで、綺麗にStatic Meshを並べてくれます。<br>
今回説明するのは、直線上に配置するBluePrintですが、これを応用することで円形に並べることも可能です。<br>
<br>
できるだけわかりやすく説明するように心がけていますが、気になるところなどありましたらフィードバックをいただけると幸いです。<br>
<br>
**※新しいタブで画像を開くと大きな表示で見ることができます。**
<br>
<br>
新規プロジェクト作成<br>
今回は、Third Personのテンプレートを使って、作っていきたいと思います。<br>
別のテンプレートでも問題ありません。<br>
スクリーンショットでは、フォルダは空白になっていますが、みなさんがいつも使っているところで構いません。<br>
プロジェクトの名前は、BP_Arrangementにしました。<br>
今回の解説では、椅子などを配置する予定ですので、スターターコンテンツ有りにしておいてください。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement00.png)
<br>
<br>
<br>
今回使用するUnreal Engineは、バージョン4.7.4を使っています。<br>
作成するBluePrintは、4.6.1でも動作します。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement01.png)
<br>
<br>
<br>
BluePrintsのフォルダを選択して、その中にBluePrintクラスを作成します。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement02.png)
<br>
<br>
親クラスは、Actorを選択します。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement03.png)
<br>
<br>
<br>
作成したBleuPrintの名前は、BP_Arrangementにしました。
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement04.png)
<br>
<br>
<br>
作成したBluePrintを開いてみましょう。<br>
ビューポートには、中心に球が表示されていると思います。<br>
(4.6.1の場合には、表示が違うと思います。)<br>
これから今回使うBluePrintへ変更していきたいと思います。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement05.png)
<br>
<br>
<br>
Billboardの追加<br>
左上のコンポーネントを追加からBillboardを追加します。<br>
これは、シーンにアクターを配置した時にわかりやすくするためで、特に必要な作業ではありません。<br>
Billboardに変更しない場合には、シーン上には、球が表示されます。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement06.png)
<br>
<br>
<br>
Billboardを追加するとビューポートの表示が球からドラゴンの頭(?)に変わったと思います。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement07.png)
<br>
<br>
<br>
BluePrintをコンパイルして、シーンに配置してみましょう。<br>
BluePrintをシーンに配置するには、作成したBluePrintをコンテンツブラウザからシーンへドラッグアンドドロップします。<br>
これで、シーン上にBluePrintのActorが追加されました。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement08.png)
<br>
<br>
<br>
作成したBluePrintのConstruction Scriptのタブを選択します。<br>
今回作成するBluePrintは、こちらに作成していきます。<br>
皆さんがいつも作成しているEventGraphとは違うので注意してください。<br>
このConstruction Scriptは、sｃvレイボタンを押さなくても動作するものになります。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement09.png)
<br>
<br>
<br>
終点を表すEnd Positionの変数を追加<br>
今回は、始点から終点まで指定されたStatic Meshを配置するというものです。<br>
始点は、Actorの座標を基準にしますが終点を指定する必要があります。<br>
そのための座標がこのEnd Positionになります。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement10.png)
<br>
<br>
<br>
作成した変数の方をVectorへ変更。<br>
新規に作成した変数の型がVectorではない場合には、Vectorへ変更してください。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement11.png)
<br>
<br>
<br>
作成した変数を編集可能にします。<br>
変数名の横にあるアイコンをクリックして、目が開いた状態にします。<br>
これで、シーンに配置した際に、Actorの詳細から値を変更できるようになります。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement12.png)
<br>
<br>
<br>
3D Widgetとして使えるようにする。<br>
終点の座標を数値を入力して調整するのも良いですがマウスで自由に動かして調整するほうがより焼成しやすいと思います。<br>
それを可能にするのが3D Widgetです。<br>
変数の詳細にある、3Dウィジェットを表示にチェックを入れます。<br>
Blueprintをコンパイルしておきます。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement13.png)
<br>
<br>
<br>
3D Widgetの表示確認<br>
レベルの表示に切り替えます。<br>
先ほど表示されているドラゴンのアイコンの上に、End Positionと表示されているのがわかると思います。<br>
(スクリーンショットでは、少しわかりにくいかもしれません・・・)<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement14.png)
<br>
<br>
<br>
3D Widgetを動かしてみよう<br>
3D Widgetの部分を選択して、動かしてみましょう。<br>
ドラゴンのアイコンとは、別に動かすことができると思います。<br>
これから、このドラゴンの頭を始点として、3D Widgetの位置を終点として、Static Meshを配置できるようにしていきたいと思います。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement15.png)
<br>
<br>
<br>
Static Meshを並べて表示するための準備を進めたいと思います。<br>
<br>
Static Mesh Componentの追加<br>
BluePrintに戻って、必要なノードを配置していきます。<br>
右クリックからStatic Mesh Componetを追加します。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement16.png)
<br>
<br>
<br>
Construction Scriptとノードをつないでください。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement17.png)
<br>
<br>
<br>
Set Static Meshを追加<br>
Static Mesh ComponentのReturn Valueからドラッグしてラインを出した状態で右クリックします。<br>
Set Static Meshが表示されると思うので、選択してノードを追加します。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement18.png)
<br>
<br>
<br>
追加したノードがつながった状態であることを確認します。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement19.png)
<br>
<br>
<br>
表示するStatic Meshの選択<br>
Set Static MeshのNew Meshをクリックして、表示したいStatic Meshを選択します。<br>
今回は、SM_Chairを選択しました。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement20.png)
<br>
<br>
<br>
コンパイルして、表示を確認してみましょう。<br>
この状態では、開始位置のみに選択した椅子のモデルが表示されているだけです。<br>
これから終点に向かって、たくさんの椅子を並べていく処理を追加してます。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement21.png)
<br>
<br>
<br>
並べる個数を指定する変数を追加<br>
始点から終点までStatic Meshをいくつ並べるかを決める変数追加します。<br>
変数名は、Items<br>
変数の型は、整数<br>
値の範囲を1から100に設定しました。<br>
値の上限は、任意に設定して構いません。<br>
値の下限は、1にしておいてください。<br>
この設定をするとエディタ上からは1から100までの値しか受け取れなくなります。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement22.png)
<br>
<br>
<br>
構造体ピンの分割<br>
今後の作業がしやすいようにStatic Mesh ComponentのRelative Transformを分割しておきます。<br>
Relative Transformを右クリックして、構造体ピンを分離を選択します。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement23.png)
<br>
<br>
<br>
Relative Transformが各要素ごとに分離されました。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement24.png)
<br>
<br>
<br>
今回作成するBluePrintの完成形は、このような形になります。<br>
各部分ついて説明していきたいと思います。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement25.png)
<br>
<br>
<br>
指定された個数Static Meshを配置するための準備<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement28.png)
<br>
<br>
<br>
指定された個数は、Itemsの変数に入っています。<br>
この値を参照して、Static Meshを繰り返し配置していくということを行います。<br>
繰り返しの処理には、ForLoopという機能を使います。<br>
ForLoopのLast Indexは、指定された値まで処理を繰り返すので、Itemsから1を引いています。<br>
配置する個数が10の場合には、ForLoopは、0から9まで値の間繰り返しの処理を行います。<br>
<br>
ForLoop<br>
https://docs.unrealengine.com/latest/JPN/Engine/Blueprints/UserGuide/FlowControl/index.html<br>
<br>
<br>
Clampは、指定された2つの値の間に収まるような値を返します。<br>
入力した値が1より小さい場合には、1を<br>
入力した値が100よりも大きい場合には、100を返します。<br>
<br>
Clamp<br>
https://docs.unrealengine.com/latest/INT/BlueprintAPI/Math/Float/Clamp_Float_/index.html<br>
<br>
<br>
<br>
配置する間隔を求めて、配置位置を決める。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement29.png)
<br>
<br>
<br>
Static Mesh間の幅は、End Position / (Items - 1)で、求めます。<br>
一個あたりの間隔がわかれば、何番目に配置するStatic Meshかわかれば配置する座標は決定できます。<br>
何番目の配置かを知るには、ForLoopのIndexを使用します。<br>
座標求められたので、Static Mesh ComponentのRelative Transform Locationへ設定します。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement36.png)
<br>
<br>
<br>
配置の確認をしてみよう！<br>
BluePrintをコンパイルして、動作をシーン上で確認してみましょう。<br>
Itemsの値を5へ変更してみましょう。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement26.png)
<br>
<br>
<br>
Itemsの値を10へ変更してみましょう。<br>
End Positionを移動して、配置がどうなるか確認してみてください。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement27.png)
<br>
<br>
<br>
これで、完成でも良いのですが、今のままだと一種類のStatic Meshしか配置できません。<br>
これを別のStatic Meshへ変更できるように、BluePrintを改良しましょう。<br>
Static Mesh型の変数を追加します。<br>
デフォルトの値は、SM_Chairにしておきます。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement32.png)
<br>
<br>
<br>
作成した変数をSet Static MeshのNew Meshへつなぎます。<br>
BluePrintをコンパイルします。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement37.png)
<br>
<br>
<br>
詳細に、Meshの項目が追加されていると思います。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement33.png)
<br>
<br>
<br>
このMeshの値をSM_TableRoundへ変更してみましょう。<br>
椅子からテーブルへ変わったと思います。<br>
これで、ひとつのBluePrintでいろいろなStatic Meshが配置できるようになりました。<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement34.png)
<br>
<br>
<br>
いかがだったでしょうか？<br>
ほんのわずかなノードで、かなり効果的なことができることがわかっていただけたかと思います。<br>
この記事を読んで、BluePrintに興味を持っていただけたら幸いです。<br>
<br>
<br>
配置する際に、回転や拡大率を変更することで、こんなこともできます。<br>
少しずつ回転しながら配置<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement30.png)
<br>
<br>
配置するごとに大きくなる<br>
![](https://dl.dropboxusercontent.com/u/44243051/UE4/BP_Arrangement/UE4BPArrangement31.png)
<br>
<br>
これは、皆さんへの課題としますね。<br>
いろいろなものを作ってみてください。<br>
<br>
<br>
それでは、楽しいBluePrintライフを！！<br>
<br>
<br>
<br>
参考文献<br>
[Unreal Engine | 1.2 - Automatic Wall](https://docs.unrealengine.com/latest/JPN/Resources/ContentExamples/Blueprints_Advanced/1_2/index.html)<br>
[Unreal Engine | 1.3 - Automatic Ring](https://docs.unrealengine.com/latest/JPN/Resources/ContentExamples/Blueprints_Advanced/1_3/index.html)<br>
Swing Ninja<br>