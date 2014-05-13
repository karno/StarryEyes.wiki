# Krile StarryEyesの動作環境

## 推奨動作環境
* Windows 8.1 x64
* 1コアあたり 2GHz 以上、2コア以上のマルチコアプロセッサ
* 8GB 以上のRAM
* 4GB 以上の空き領域があるSSDドライブ
* 以下の条件を満たす、DirectX 9.0Ex 以降に対応したグラフィックカード  
VRAM 120MB以上、Pixel Shader 2.0以降、Vertex Shader 2.0以降、4つ以上のMulti Texture Unit 
* 8Mbps 以上の安定したブロードバンド回線
* Microsoft IME

Windows エクスペリエンス インデックス 6 以上が目安です。  
Windows 8.1では WIN SCORE SHARE がおすすめ: http://soundengine.jp/software/winscoreshare/


## 最小動作環境
.NET Framework 4.5, .NET Framework 4.5.1 がインストールできる/インストールされているオペレーティングシステム:
* Windows Vista SP2 (x86/x64)(Starter エディションを除く)
* Windows 7 SP1 (x86/x64)
* Windows 8 (x86/x64)
* Windows 8.1 (x86/x64)
* Windows Server 2008 SP2 (x86/x64)
* Windows Server 2008 R2 SP1 (x64)
* Windows Server 2012 (x64)
* Windows Server 2012 R2  (x64)

また、Desktop Window Managerが有効である必要があります。
* Windows 8以降では常に有効です。
* Windows Vista/7ではWindows Aeroが有効である必要があります。さらに、DirectX 9.0Ex 以降、シェーダーモデル 2.0以降に対応したビデオカードが必要です。
* Windows Server系統のオペレーティングシステムでは「デスクトップ エクスペリエンス」機能の有効化が必要な場合があります。

.NET Framework のシステム要件:  
* 1GHz以上のプロセッサ
* 512MB 以上のRAM
* 850MB 以上のディスク領域(x64の場合、2GB以上のディスク領域)


## 環境によって確認されている不具合
### ATOKは入力中に入力内容が消えることがあります。  
ATOK 2014向けユーザー(ATOK Passport/定額制ユーザーを含む)にパッチがすでに配布されています。適用してご利用ください。  

32bit用パッチ: [ATOK 2014 for Windows アップデートモジュール　－32ビットOS用－](http://support.justsystems.com/faq/1032/app/servlet/qadoc?QID=054446)
  
64bit用パッチ: [ATOK 2014 for Windows アップデートモジュール　－64ビットOS用－](http://support.justsystems.com/faq/1032/app/servlet/qadoc?QID=054447)

または、[テキストサービスを使用しない設定にする](http://support.justsystems.com/faq/1032/app/servlet/qadoc?QID=049863)ことで、症状を抑えることができますが、Windows Store App上でATOKを利用することができなくなります。

### Mac BootCampや各種Virtual Machine上で正しく動作しないことがあります。  
あなたの環境以外で再現しない場合、VMや各種ユーティリティとの相性が悪いか、もしくはそれらのバグです。サポート対象外となります。  
ハードウェアレンダリングをしない設定にすることで改善する可能性がありますが、MacはMacのアプリをご利用いただくのが最も賢い選択かと思われます。