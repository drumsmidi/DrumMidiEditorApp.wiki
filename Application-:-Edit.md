# Editer

<img width="967" alt="image" src="https://user-images.githubusercontent.com/97685486/182816036-aaeca4ff-41f9-45dd-9d94-70032b06513d.png">

# 機能概要

## シート操作

### 小節移動

選択した小節番号の位置へ移動します。  
<img width="548" alt="image" src="https://user-images.githubusercontent.com/97685486/187019775-d91de86e-5f52-472f-a742-cccd49d6ac91.png">

### シート移動

シート移動を左クリック  
<img width="76" alt="image" src="https://user-images.githubusercontent.com/97685486/187024222-b76f4d0d-ea09-4c42-8aa5-2a331e3102e6.png">

ポップアップされた領域をマウス左でスライドさせ、シート位置を移動  
（ドラッグ開始位置を基準に、スライドした位置までの差分を等間隔で移動させます）  
<img width="330" alt="image" src="https://user-images.githubusercontent.com/97685486/187024239-492ee9b6-cae9-4055-9350-e7061e56eadd.png">

### 小節分割数

1小節内の分割数を指定することで、指定した間隔でノート入力を行えます  
<img width="61" alt="image" src="https://user-images.githubusercontent.com/97685486/187024375-3ffc16f2-4082-42fd-aed0-9537f2f164c4.png">

128分割で入力  
<img width="464" alt="image" src="https://user-images.githubusercontent.com/97685486/187024442-e1d5b23a-e593-4a36-94c3-19e8b92ffb86.png">

16分割で入力  
<img width="462" alt="image" src="https://user-images.githubusercontent.com/97685486/187024475-dd86f769-4386-4226-9b79-054f6ff62912.png">

### サポート線

[Measure no] の赤枠の範囲内で、マウス左でスライドさせるとスライドした分の等間隔のサポート線を表示します  
（マウス右クリックで、サポート線を解除）  
<img width="464" alt="image" src="https://user-images.githubusercontent.com/97685486/187027940-24118982-2eb0-4f37-8603-c4e6443a7ec7.png">  
<img width="461" alt="image" src="https://user-images.githubusercontent.com/97685486/187027993-58af429f-cf64-46be-b90b-8c847cd24e56.png">

### シートの行列の幅調整

１セルのサイズを指定します  
<img width="149" alt="image" src="https://user-images.githubusercontent.com/97685486/187028042-25a222d9-1e9e-4cbc-be53-6cf47ba8eb7a.png">

<img width="581" alt="image" src="https://user-images.githubusercontent.com/97685486/187028074-e9b496f0-3da4-4dba-83ee-2aa034bdb0f7.png">

<img width="582" alt="image" src="https://user-images.githubusercontent.com/97685486/187028096-52cc1004-9020-4b8a-8e96-6cf8d4a45a04.png">

## ノート編集

### 入力音量

ノートON の音量を指定します。  
<img width="92" alt="image" src="https://user-images.githubusercontent.com/97685486/187024558-f650b73c-c2ce-4119-8bb5-6124a6731f6a.png">

指定後、ノートONを設定すると指定した音量でノートONが登録されます。  
<img width="400" alt="image" src="https://user-images.githubusercontent.com/97685486/187024633-16bccf9c-1f1e-4ca4-911b-541f32e4e25b.png">

### ノート入力・削除

ノートON/OFF の入力切替を行います。  
<img width="85" alt="image" src="https://user-images.githubusercontent.com/97685486/187028446-562096a0-85f9-496f-9b70-9195c24e419d.png">

指定位置で  
- マウス左クリックでノート入力  
- マウス右クリックでノート削除  
<img width="321" alt="image" src="https://user-images.githubusercontent.com/97685486/187028520-7441c914-5deb-44ea-8400-633c6d14f212.png">

> ノートOFF は試しに作成したので、使用はお勧めしません

### 範囲選択

<img width="332" alt="image" src="https://user-images.githubusercontent.com/97685486/187028793-47882537-d61d-4bd0-942c-5688783cb607.png">

マウス左押下後、マウスを移動させることで範囲選択モードとなります。  
<img width="388" alt="image" src="https://user-images.githubusercontent.com/97685486/187028774-7b0e6b03-1dca-4e37-a2da-110b8cd19196.png">

| タイプ | イメージ |
| --- | --- |
| Normal | 入力した範囲内を選択<br><img width="174" alt="image" src="https://user-images.githubusercontent.com/97685486/187028900-c2f0f4f8-cd0f-49c5-a393-c5c917802803.png"> |
| Split | 範囲内の左 または 右側の全てを選択します<br><img width="353" alt="image" src="https://user-images.githubusercontent.com/97685486/187028913-47baeaf6-b44d-41e1-ab53-6ed11c005e37.png"> |
| All | 範囲内の行全てを選択します<br><img width="296" alt="image" src="https://user-images.githubusercontent.com/97685486/187028926-e4aa3c47-47b3-48d5-9db8-ea8803c4f404.png"> |

#### 範囲選択 機能

範囲選択を  
- マウス左 ドラッグ＆ドロップで、ノート/BPMの移動  
- マウス右クリックで範囲選択内のノート/BPMを削除  
- Ctrl + マウス左クリックで、範囲選択内のノート/BPMをコピー  
  再度、Ctrl + マウス左クリックすることで、その位置を基準にコピーした情報を貼り付けます  

> BPMは、[範囲選択にBPMノートを含める] を ON にしている場合のみ対象となります

### MidiMap選択

選択した MidiMapGroup or MidiMap の音量を Volume 領域に表示します。
<img width="354" alt="image" src="https://user-images.githubusercontent.com/97685486/187028668-98b0954a-8f32-462d-af21-2896726f74e9.png">

### 音量編集モード

音量編集モードを指定します。  
<img width="98" alt="image" src="https://user-images.githubusercontent.com/97685486/187024740-1fe39813-e15b-4a9f-a271-0d4c269fcaba.png">

Volumeエリアで音量編集モード別の操作で対象ノートONの音量変更を行います。  
<img width="466" alt="image" src="https://user-images.githubusercontent.com/97685486/187024823-695e3440-b44d-4081-a909-f1ba476807da.png">

| モード | イメージ |
| --- | --- |
| FreeHand | フリーハンド<br><img width="334" alt="image" src="https://user-images.githubusercontent.com/97685486/187027126-c96d797c-196a-4cff-9398-2c432a2602e0.png"> |
| StraightLine | 直線<br><img width="311" alt="image" src="https://user-images.githubusercontent.com/97685486/187027136-6506b6b7-dbe4-4eb7-b6aa-aa610d8a245e.png"> |
| Curve1 | ベジエ曲線<br><img width="299" alt="image" src="https://user-images.githubusercontent.com/97685486/187027154-262f7aa0-3189-4550-b1b4-2fa86580f6a7.png"> |
| Curve2 | ベジエ曲線<br><img width="293" alt="image" src="https://user-images.githubusercontent.com/97685486/187027169-e21fa6a4-4302-4682-ab98-528656a1d671.png"> }
| Curve3 | ベジエ曲線<br><img width="292" alt="image" src="https://user-images.githubusercontent.com/97685486/187027189-866eeaff-fd2f-4309-baac-9b5977866b02.png"> |
| Curve4 | ベジエ曲線<br><img width="293" alt="image" src="https://user-images.githubusercontent.com/97685486/187027199-6fa33e8e-37aa-4807-8160-09e88e5917f1.png"> |
| UpDown | 始点と終点間の音量差を加算<br><img width="301" alt="image" src="https://user-images.githubusercontent.com/97685486/187027210-e38d0546-8ab9-414d-b5cd-2a7627e2855a.png"><br><img width="299" alt="image" src="https://user-images.githubusercontent.com/97685486/187027220-15da385b-0d34-46ed-9e19-95a1e004fe57.png"> |
| IntonationHL | 始点と終点間の音量差を加算<br>但し、始点より高い音量は＋、始点より低い音量はーで加算<br><img width="300" alt="image" src="https://user-images.githubusercontent.com/97685486/187027237-025d4d3c-5b81-40df-b9c3-d969d015b348.png"><br><img width="316" alt="image" src="https://user-images.githubusercontent.com/97685486/187027247-4f8c8ac5-2591-422b-8dc4-c1fa165a3089.png"> |
| IntonationH | 始点と終点間の音量差を加算<br>但し、始点より高い音量のみ加算<br><img width="298" alt="image" src="https://user-images.githubusercontent.com/97685486/187027261-00ef1348-7115-4ea6-8335-803bac7e6be5.png"><br><img width="299" alt="image" src="https://user-images.githubusercontent.com/97685486/187027274-35f144f8-5548-497a-bbe0-f951edb7c3e7.png"> |
| IntonationL | 始点と終点間の音量差を加算<br>但し、始点より低い音量のみ加算<br><img width="297" alt="image" src="https://user-images.githubusercontent.com/97685486/187027284-a254a2fe-a62b-4c23-af1e-89a67212e009.png"><br><img width="310" alt="image" src="https://user-images.githubusercontent.com/97685486/187027294-ab448b9a-a8aa-4bc3-8c3f-7bc362a3f5d8.png"> |

### Undo/Redo

ノート/BPM 入力の Undo/Redo を実行します。  

> 検証不十分：不具合あり

### WaveForm

周波数解析 試作  

> 自動採譜とか自作できないかなと思って、試作した機能。非推奨

<img width="960" alt="image" src="https://user-images.githubusercontent.com/97685486/187029266-9560fad2-42e9-4d0c-a0e0-94943a8fd037.png">
