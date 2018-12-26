MUCOM88をWindows上で動作させるためのシステムです。
コマンドライン版、GUI版の両方が用意されています。

		mucom88win.exe         Windows GUI版エディタ
		FmToneEditor.exe       Windows GUI版音色エディタ
		mucom88DatToTxt.exe    Windows GUI版音色変換ツール
		mucom88.exe            Windows コマンドライン版

MUCOM88 Windowsを使用することにより、音楽記述に特化した言語MML(Music Macro Language)として記述された音楽を、PC-8801の音源と同様に演奏させることができます。
また、SCCI(Sound Chip Common Interface)を経由することで実際のFM音源チップ(YM2608)による演奏をサポートしています。

- 最新版ダウンロード https://onitama.tv/mucom88/index.html
- 更新履歴 https://github.com/onitama/mucom88/blob/master/package/history.txt
- ライセンス https://github.com/onitama/mucom88/blob/master/package/license.txt

## 動作環境

MUCOM88 Windowsは、サウンド再生が可能なWindows XP以降のシステム上で動作します。
Windowsのサウンド再生処理には、DirectX8以降のDirectSoundを使用しています。Windows XP以降の環境では、追加のコンポーネントを用意することなく動作させることができます。
FM音源、PSGサウンドのエミュレーションは32bit/55KHzで合成し、出力されています。古いマシンでは、負荷が大きい場合があります。

MUCOM88 Windowsは、オリジナルのMUCOM88で使用されていたコード(Z80)を仮想的にエミュレーションし、FM音源ジェネレーター(fmgen)を介して	演奏します。オリジナルと同様の動作で、MMLの解釈、演奏をさせることが可能になっています。
動作に際して、PC-8801のBIOSやROM、ディスクイメージは必要ありません。

## ファイル形式の概要

MUCOM88 Windowsで扱うことのできるフォーマットは、以下の通りです。

	・.MUC形式      PC-8801上で動作するMUCOM88(MUSIC LALF)の書式で
	                記述されたMML(行番号を除く)SJIS形式のテキストファイル
	                として保存したもの。
	                FM音源(YM2608)6声、ADPCM1声とリズム音源6声、PSG3声の
			コントロールが可能です。
	                MMLの詳細はMUCOM88のマニュアルを参照下さい。

	・.MUB形式      MUC形式をバイナリに変換したファイル形式。
	                演奏データ及びFM音色、ADPCMデータを内包します。

	・.dat形式      FM音源のプリセット音色を保存しているファイルです。
	                voice.datファイルを標準的なプリセット音色として
	                使用します。これは、PC-8801版のMUCOM88(MUSIC LALF)
	                で使用されていたファイルと互換性があります。

	・.bin形式      ADPCM音源波形データを保存しているファイルです。
			mucompcm.binファイルを標準で使用します。
			PC-8801版のMUCOM88(MUSIC LALF)で使用されていた
			データを変換して使用することが可能です。

## 使い方の概要

Windows GUIベースでMMLの編集と演奏が可能です。
「mucom88win.exe」を起動すると、エディタの画面となりMMLの編集ができるようになります。基本的な操作は、以下のキーかボタンで行います。

		メニュースクリーン呼び出し ([F1]キー)
		編集中のMMLを保存 ([ctrl]+[S]キー)
		編集中のMMLを演奏 ([F5]または[F12]キー)
		演奏の停止 ([ESC]キー)
		演奏の早送り([ctrl]+[F1]キー)
		音色エディタの起動(V.EDITボタン)

MMLの編集画面では、

		A t190@30v15 cdefgab>c

など「チャンネル(A～K)」「スペース」「MML記述」という組み合わせで各行に書いたものが、そのまま演奏されます。
基本的には、自由にMMLを記述し[F5]で演奏(MMLコンパイル)させながら曲を作成するスタイルになります。画面下にある数行のウインドウに、	MMLコンパイルの結果やメッセージが表示されます。
MMLの記述にエラーがあった場合も、そこに表示されます。
MMLは、テキストファイルとして読み込み・保存ができるので気軽な気持ちで読み書きが可能です。

MML記述についての詳細は、「MUCOM88_REF.txt」を参考にしてください。
また、サンプルMML(sampl1～sampl3)も、実際の作成に役立つはずです。
MML編集以外の操作は、[F1]キーで呼び出されるメニュースクリーンから行います。

## 一時ファイルについて

mucom88win.exeでは、MML演奏(コンパイル)時に一時ファイルをMUCファイルがあるフォルダと同じ場所に作成します。

		mucommml      編集中のMMLを出力した一時ファイル
		mucombin      編集中のMMLをバイナリ出力した一時ファイル

これらの一時ファイルは、通常時は必要ありませんので削除しても問題ありません。もし、エディタがエラーなどで強制終了されて、ファイルの編集ができなかった際には、最後に演奏したデータをmucommmlから復元することができます。

また、エディタの設定は、以下のフォルダに保存されています。

	/User/ユーザー名/AppData/Roaming/MUCOM88/mucom88win.ini

アンインストール時や、設定を初期化する際は、該当フォルダを削除してください。
