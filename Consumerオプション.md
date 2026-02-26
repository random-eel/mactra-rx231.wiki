<p align="center">
<img width="40%" src="https://github.com/random-eel/mactra-rx231/blob/main/images/customizer-image-consumer-0.png">
</p>  

## Consumer Page とは?  
標準のキー操作を送信する機能ではなく、マルチメディア機器・機能をコントロールするための機能。  
メディア(音楽・動画等)の再生・停止、ボリューム変更など。  
Windows自体では一部のキーのみ対応しているらしい。  
### 使い方
1) 変更したいキーをクリック
2) Consumer にチェックを入れる
3) コンシューマ機能に対応する16進数を入力する(下のテキストボックス)
4) 確認ボタンを押す
#### コンシューマ機能のリスト  
  
[USB.orgのHID Usage Tables](https://usb.org/sites/default/files/hut1_7.pdf#page=126) の "Consumer Page (0x0C)" にある数値を入力  
[rockavoldy氏のリスト](https://gist.github.com/rockavoldy/5de48f8d0a1cb781f3197d6a2633bb0a) 及び [Microsoft公式](https://learn.microsoft.com/en-us/previous-versions/windows/hardware/design/dn613956(v=vs.85))
 に Windowsで標準対応しているキーのリスト  
[Citillara氏のgist](https://gist.github.com/Citillara/fed3bf32f21afaa0839af1390cfb7ffc) に レジストリ変更で任意アプリの起動を可能にする方法

tl;dr:  
|Hex|機能|AppKey|  
|---|---|---|  
|`0xB5`|次の曲| |
|`0xB6`|前の曲| |
|`0xB7`|停止| |
|`0xCD`|再生/停止| |
|`0x6F`|画面輝度+| |
|`0x70`|画面輝度-| |
|`0xE2`|ミュート|8|
|`0xE5`|低音ブースト| |
|`0xE9`|音量+| |
|`0xEA`|音量-| |
|`0x0152`|低音+| |
|`0x0153`|低音-| |
|`0x0154`|高音+| |
|`0x0155`|高音-| |
|`0x0183`|起動: プレイヤー(?)|16|
|`0x018A`|起動: eメール|15|
|`0x0192`|起動: 電卓|17|
|`0x0194`|起動: エクスプローラ|18|
|`0x0221`|操作: 検索|5|
|`0x0223`|操作: ホーム|7|
|`0x0224`|操作: 戻る|1|
|`0x0225`|操作: 進む|2|
|`0x0226`|操作: 停止|4|
|`0x0227`|操作: 更新|3|
|`0x022A`|操作: ブックマーク|6|  
  
### AppKeyの動作の変更  
1. レジストリエディタで以下を開く    
`HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\AppKey\`  
2. 変更したいキーのAppKeyの数字が書いてあるフォルダアイコンを選択  
3. 文字列型の値を作り、名前を "ShellExecute", 値を起動したいアプリやスクリプトの名前にする  
4. ???
5. Profit!







