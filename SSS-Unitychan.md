今回、Subsurface Scatteringのテストに使用したマテリアルのパラメータの設定について簡単に説明します。
![](https://dl.dropboxusercontent.com/u/44243051/UE4/unitychan000.png)


マテリアルのパラメータについて

モデルは、説明する必要は無いでしょう。

背景には、マーケットプレイスにあるLightroomをそのまま利用しています。

スキン関係以外のマテリアルは、MetalicとRoughness用にScalarParameterを追加して、Material Instanceからパラメータを調整できるようにしています。
![](https://dl.dropboxusercontent.com/u/44243051/UE4/unitychan_body.png)
![](https://dl.dropboxusercontent.com/u/44243051/UE4/unitychan_bodyinst.png)
bodyは、Metalic 0.1、Roughness 0.2

Effectorは、Metalic 1.0 Roughness 0.0

スキンレンダリングは、Shading ModeをSubsurface Profileに変更して、Subsurface Profileからパラメータを渡しています。
![](https://dl.dropboxusercontent.com/u/44243051/UE4/unitychan_skin.png)

Subsurface Profileの値は、画像ファイルを確認して下さい。
![](https://dl.dropboxusercontent.com/u/44243051/UE4/unitychan_skinssprofile.png)


各パラメータに関しては、下記のサイトを参照。

[Unreal Engine | サブサーフェス プロファイルのシェーディング モデル](https://docs.unrealengine.com/latest/JPN/Engine/Rendering/Materials/LightingModels/SubSurfaceProfile/index.html)


特に複雑な設定などはしていないのがわかっていただけたと思います。
これだけの設定を行うだけで、素敵な結果が得られるUE4は、本当にすごいですね。

以下、サンプル画像。
![](https://dl.dropboxusercontent.com/u/44243051/UE4/unitychan001.png)
![](https://dl.dropboxusercontent.com/u/44243051/UE4/unitychan002.png)
![](https://dl.dropboxusercontent.com/u/44243051/UE4/unitychan003.png)