# APSK-S
## 設定方法
1. コマンドで操作する設定の場合
***
1. `/apsk-survival-setting` を実行します
2. 変更する設定のオプション名を確認します(日本語名の隣に書いてある文字列です)
3. `/apsk-survival-setting <オプション名> <変更先値>` を実行します。<br>
<オプション名>には2で確認したオプション名を、<変更先値>には変更先の値を入力してください
> 設定によって変更先値が変わります。<br>後述の設定可能値についてを参照してください
***
2. skript側で操作する設定の場合
***
1. skriptのファイルを開きます。
2. options内に設定があるため後述の設定可能値についてを参照して変更してください
***
## 機能と初期設定(コマンド)
記述フォーマット: 設定名 = 初期設定 : 設定可能値
> 設定可能値について  
`true/false` : 有効/無効  
`<number>` : 数字  
`<timespan>` : 時間 (例 50 minutes など)  
***
1. 木の一括破壊 = `false : true/false`  
2. エンティティのHPの倍率設定 = `1 : <number>`  
3. 一部クリーチャー(動物など)死亡時のモブのスポーン = `false : true/false`  
4. アンデッドの炎上回避 = `false : true/false`  
5. シルバーフィッシュの石採掘時の出現 = `0 : <number>`   
6. 設定したモブからのダメージ増加倍率 = `1 : <number>`  
7. クリーパー死亡時の爆発威力 = `0 : <number>`  
8. プレイヤー死亡時の墓生成 = `false : true/false`  
9. プレイヤーの無敵時間(s) = `1 second : <timespan>`  
***
1,3,6,8については後述のskript側コンフィグにて詳細設定が可能です。
## 機能と初期設定(skript側)
***
`Isgraveshitboxcontainsigns : false #墓の破壊判定に看板を含むか?`  
`issplashwhenvillagerchange : false #村人がウィッチに変化したとき即時ダメージを周囲に付与するか?`  
`ismakedamagewhenpigchange : false #豚がゾンビピッグマンに変化したとき0ダメージを自動付与するか?(自動敵対化させるか?)`  
`mobdamagemagnilist : "zombie skeleton blaze" #ダメージ増加倍率を付与する対象`  
`isspawnzombiewhengravedestroyed : false #墓破壊時にゾンビをスポーンさせそのゾンビに死亡時遺品を落とさせるか。`  
`issetspawnedzombiesattrtovictim : false #isspawnzombiewhengravedestroyedがtrueの時のみ適用。 上記のゾンビのattrを死亡者のattrにする`  
`maxloopcountoftreebreaking : 50 #原木の一括破壊の最大ループ数`  
`loopwaitontreebreakwhile : false #原木の一括破壊のウェイトをwhileループ一周時にかけるように変更します。速度は上がりますがサーバーに負荷がかかります`  
`optiondisabledworlds : "option" #機能を無効化するワールド(木こりのみ別枠)` 備考: disabled_worldと入力した場合 この文字列にワールド名が含まれているワールドが対象になります  
`treebreakdisabledworlds : "" #木こりを無効化するワールド`
***