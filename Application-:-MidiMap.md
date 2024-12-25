# MidiMapページ

MidiMapSet を設定する画面です。
<img width="1085" alt="image" src="https://user-images.githubusercontent.com/97685486/182606458-6c319371-aa84-4b03-94c1-e7989b987696.png">

# 機能概要

## 適用ボタン

編集中の MidiMapSet の内容を正本に反映します。

## インポートボタン

取込対象のテンプレートファイル(.dms)を選択後  
『既存⇒インポート先へのMidiMap置換』と『インポートMidiMapSet』を表示します。

<img width="785" alt="image" src="https://github.com/drumsmidi/DrumMidiEditorApp/assets/172901992/bbb3b9c5-8b29-4e08-933e-c2c2df341a4a">

> テンプレートファイル保管  
> https://github.com/drumsmidi/Template-MidiMapSet

### 『既存⇒インポート先へのMidiMap置換』

既存MidiMapSetでノートの入力があるMidiMapの一覧を表示します。

<img width="361" alt="image" src="https://user-images.githubusercontent.com/97685486/182596477-6faa5179-c058-4048-b947-2f2706e2848b.png">

- 上部

　既存MidiMapSetでノートの入力があるMidiMap

- 下部

　インポートMidiMapSetのMidiMap（ノート置換先）  
　初期値として、置換先のMidiMap で同一のMIDI番号が設定されているアイテムの情報を設定します。

> 『インポートMidiMapSet』 のアイテムをドラッグし  
> 『既存⇒インポート先へのMidiMap置換』へドロップすることで、置換先のMidiMapを設定できます。

## エクスポートボタン

出力先ファイルを指定し、MidiMapSetのテンプレートファイル(.dms)を保存します。  
（現在編集中の情報を保存）

出力ファイルの中身（サンプル）  
```XML
<DMS VERSION="1.0">
  <MIDIMAPSET CHANNEL="0">
    <MIDIMAPGROUP DISPLAY="0" KEY="0" NAME="[Cowbell]" VOLUME="27">
      <MIDIMAP DISPLAY="1" KEY="0" NAME="Hit" MIDI="56" VOLUME="0" COLOR="#FFFFFF00" SCALE="" />
    </MIDIMAPGROUP>
    <MIDIMAPGROUP DISPLAY="1" KEY="1" NAME="[Hi-Hat]" VOLUME="27">
      <MIDIMAP DISPLAY="1" KEY="3" NAME="Open 3" MIDI="26" VOLUME="0" COLOR="#FF6FFFFF" SCALE="" />
      <MIDIMAP DISPLAY="1" KEY="2" NAME="Open 2" MIDI="25" VOLUME="0" COLOR="#FF00FFFF" SCALE="" />
      <MIDIMAP DISPLAY="1" KEY="1" NAME="Open 1" MIDI="24" VOLUME="0" COLOR="#FF80FFFF" SCALE="" />
    </MIDIMAPGROUP>
    <PLAYER MODE="Sequence">
      <PLAYERGROUP KEY="0" X="100" Y="100" MAGNIFICATION="1" />
      <PLAYERGROUP KEY="1" X="100" Y="100" MAGNIFICATION="1" />
    </PLAYER>
    <PLAYER MODE="SequenceVertical">
      <PLAYERGROUP KEY="0" X="100" Y="100" MAGNIFICATION="1" />
      <PLAYERGROUP KEY="1" X="100" Y="100" MAGNIFICATION="1" />
    </PLAYER>
    <PLAYER MODE="Score">
      <PLAYERGROUP KEY="0" X="100" Y="100" MAGNIFICATION="1" />
      <PLAYERGROUP KEY="1" X="100" Y="100" MAGNIFICATION="1" />
    </PLAYER>
    <PLAYER MODE="Simuration">
      <PLAYERGROUP KEY="0" X="100" Y="100" MAGNIFICATION="1" />
      <PLAYERGROUP KEY="1" X="100" Y="100" MAGNIFICATION="1" />
    </PLAYER>
  </MIDIMAPSET>
</DMS>
```

## キー変更

既存MidiMapSetでノートの入力があるMidiMapの一覧を表示します。

- キー変更対象の MidiMap を選択し、キー変更ボタン押下

　<img width="300" alt="image" src="https://user-images.githubusercontent.com/97685486/182600270-813977ac-0201-4f21-9145-0ae11525de35.png">

- 変更後の MidiMap を選択し、OKボタン押下

　<img width="390" alt="image" src="https://user-images.githubusercontent.com/97685486/182600883-5ce81016-9fb1-417f-ac56-29f56f702e59.png">

- 確認画面が表示されるので、Yesボタン押下でキー変換実行

　<img width="239" alt="image" src="https://user-images.githubusercontent.com/97685486/182601058-8d4e27de-847a-4d58-9c66-f51dc8e3a34e.png">

- キー変換完了

　<img width="300" alt="image" src="https://user-images.githubusercontent.com/97685486/182601513-3b1805e8-ea63-4650-b8b6-4d15d69ddffb.png">

