# Tacticool KML v2.4.0

Stable release.

Bullseye基準のAxis、Mission Line、SAM Ring、Custom Point / Line / Areaを作成し、KMLまたはGeoJSONとして出力するPWAです。インストール後は完全オフラインで動作します。

## Open App

[Tacticool KML](https://hemi-taro.github.io/tacticool-kml/)

## Install on iPhone / iPad

1. 上記URLをSafariで開きます。
2. Safariの共有ボタンから`ホーム画面に追加`を選択します。
3. ホーム画面のアイコンから起動します。

古いバージョンが表示される場合は、アプリ右上の更新アイコンを押してください。更新確認にはインターネット接続が必要です。

## Basic Use

Settingsは画面上部の歯車ボタンから開きます。入力パネルを隠していても使用できます。

1. SettingsでMagnetic VariationとDisplay formatを選択します。
2. Bullseye座標を入力します。
3. Axis、Mission Line、B/E Spider、SAM Ring、Custom Point / Line / Areaを追加します。
4. Object Listで内容を確認し、必要に応じて並べ替えます。
5. 必要ならMap LayersへKML / GeoJSONを参考表示として追加します。
6. プレビューを確認して`KML`、`GeoJSON`、または`CSV`を押します。

Object Listの並び順はプレビュー、KML出力、GeoJSON出力の順序へ反映されます。ImportはKMLとGeoJSONを読み込みます。

Map LayersはKML / GeoJSONをプレビューに重ねるだけの参考レイヤーです。Object Listには追加されず、編集・出力対象にもなりません。レイヤーごとに表示/非表示と削除ができます。iOSでも選択できるようにファイル選択は全ファイルを許可し、読み込み時に非対応ファイルを拒否します。

Previewでは右クリックまたは長押しした座標からcoordinate popupやmeasure pointを作成できます。measure pointはドラッグで移動でき、連続ポイント間の方位・距離を表示します。`Snap`を有効にすると現在のDisplay formatに合わせて座標を丸め、`To Custom`でCustom Point / Line / Areaの下書きへコピーできます。Previewは回転、拡大縮小、表示サイズの1.5倍の寸法でのPNG copy/saveにも対応します。PNGの範囲選択ボタンから、ドラッグした範囲を自動コピーでき、範囲またはPreview全体を保存できます。

PNG範囲選択中は、ホイールでズーム、右ドラッグで移動できます。タッチ操作では、1本指で範囲を選択し、2本指で地図の移動とズームができます。地図操作を始めると選択枠は解除されます。

Custom Point / Line / Areaでは、直接座標、B/E Bearing / Range、Arc、Boxからポイントを生成できます。1点はPoint、2点以上はLine、Close shape有効時はAreaとして追加されます。Line/Area作成時に各頂点を個別Pointとして同時生成できます。Arcは中心を直接座標またはAt B/Eで指定でき、ポイント数をAutoまたは3–181点のManualで設定できます。BoxはWidth/Depthの等分割または比率分割による内部線を追加できます。Box内部線の座標はObject List詳細とTable PNGで確認できます。

Color欄は小さいネイティブカラーピッカーとプリセット色から選択できます。Object Listの一覧行では小さいLine color pickerのみを表示し、項目を展開すると名前、Line color preset、Fill color、Custom Line / AreaのOffset生成を操作できます。Object ListのTable操作では、選択したObjectのNameと座標だけをPNG表としてcopy/saveできます。複数列ではObject Listの順に上から下へ配置し、各Objectの表は分割しません。詳細内で色を変更すると、一覧行とプレビューへ即時反映されます。

Axis、Mission Line、SAM Ring、Custom Point / Line / Areaは折りたたみ式です。各Addボタン横の下矢印でObject Listへ移動できます。Object Listで詳細が開いている時は右下の上矢印ですべて閉じられます。SAM RingとCustom Areaのpolygon fillは初期状態では無効です。ONにするとFill colorが表示されます。

SAM Ringは`At B/E`を選択でき、名前を省略すると`SAM {中心座標}`になります。BoxとArcは生成時にNameが空なら`BOX {中心座標}`または`ARC {中心座標}`を自動入力します。Axisの既定名は`AXIS {方位/反方位}`です。これらの短い名前やB/E表示では、入力されていない小数や分秒のゼロ埋めを省略します。内部計算とKML/GeoJSON出力の精度は維持します。

## Coordinate Input

緯度と経度は`/`、`,`、または方位記号で区切ります。DD・DDM・DMSを自動判定します。座標欄は広い画面ではdecimal keyboard、iPhone幅ではtext keyboardを使います。

- DD: `35.508333, 135.333333`
- DDM: `3530.500N / 13520.000E` or `34° 04' N / 129° 04' E`
- DMS: `353030N / 1352000E`
- GEOREF input only: `WJLL0000`

GEOREF is accepted in coordinate fields only. B/E Bearing / Range fields use numeric bearing and range.

AxisのTickmarkはMain/Subを設定できます。既定値はMain 50NM / Width 10NM、Sub 10NM / Width 5NMです。Start distanceは表示下限で、intervalの基準は常にB/Eです。Mainと同じ距離ではMainが優先されます。TickmarkはObject List上では1つのTickmark Groupとして管理され、詳細には0NM、10NMのように各線の距離を表示します。KMLでは1つのMultiGeometry Placemarkとして出力されます。

B/E SpiderはBullseyeから指定範囲のラジアル線とrange ringsをまとめて作成します。Add SpiderをONにするとSpider設定だけを展開でき、B/E座標入力は常に表示されます。Full circleが既定で、Sector指定時はStart/End radialを手入力します。Major radial intervalの既定値は30度、Minor radial intervalの既定値は10度です。000/090/180/270はCardinal、Majorは通常表示、Minorはより薄く細い線として出力されます。MajorまたはCardinalと重なるMinorは省略されます。Minor radial intervalに0を入力するとMinorは描画されません。Object List上では1つのB/E Spiderとして管理されます。

Previewには軽量化したworld coastline、緯度経度グリッド、Scale barを背景表示します。起動時にはAIP High MOA、AIP Low MOA、AIP Range、AIP Temp AreaがMap Layersへ参照レイヤーとして追加されます。これは位置関係の目安であり、KML/GeoJSON exportには含まれません。

PreviewではSpiderのradial・rangeとAxisのTickmarkにラベルを表示します。SettingsのLabel densityでAuto（重なりを自動調整）、All（画面内の全ラベル）、Offを選べ、各Objectの詳細でもShow labelsを切り替えられます。ラベルはPreviewとPNGのみに表示され、KML・GeoJSON・CSVには含まれません。

SAM Ringと中心情報のあるArcには半径ラベルを表示します。ラベルは円周または弧に沿ってドラッグでき、Object詳細のReset labelで自動位置に戻せます。位置は表示中のみ保持され、書き出しデータには含まれません。

CSV exportは、対応アプリで読み込める座標CSVを出力します。円やArcも点列として出力します。独立した線、ring、arc、polygon、Box内部線は空行で区切ります。LAT1/LON1は分が0の場合も`3500`、`12900`のように度+2桁分で出力します。

距離単位はNMです。Auto (Japan GSI 2020.0)、Auto (WMM2025)、Manualでは入力方位を磁方位として扱い、東偏を正、西偏を負として真方位へ変換します。None (True)では入力方位を真方位として扱い、磁気偏差補正を行いません。Auto (Japan GSI 2020.0)は国土地理院の2020.0年値近似式を使う日本周辺専用の概算モードです。GSI範囲外ではAuto (WMM2025)を使ってください。

## Privacy

This app does not collect or transmit data.

## Disclaimer

Do not use this tool as the sole source for navigation, flight safety, or real mission decisions. Verify coordinates, magnetic variation, and generated KML independently. Accuracy and completeness are not guaranteed.

Copyright © 2026 hemi-taro. All rights reserved. Permission to reuse, redistribute, or modify this software has not been granted.
