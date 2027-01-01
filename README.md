# SBCharMaker

*(English below)*

**ファンが作った非公式のもので、セガとは関係ありません。無料です。ゲームのROMは入っていません。ゲームやキャラクターの名前などの権利は、それぞれの権利者のものです。**

**This is an unofficial fan project, not affiliated with or endorsed by SEGA. It is free, and no game ROM is included. The names of the games and their characters belong to their respective owners.**

Supermodel3-PonMi の「Spikeout Final Edition」に追加キャラクター12人と JUNIOR、AKEMI を出すためのデータ `sbchars.pak` を、**ご自分のROMから、ご自分のPCの中で**作るツールです。

**ゲームのデータ・ROM・鍵は、このツールに一切入っていません。** 起動時に、Discord のログインと利用の確認のため、Discord と認証サーバーに通信します。ROMや作ったデータは送りません。

## 始める前に

- 使うのは、**ご自分が正当に持っているゲームから用意したデータだけ**にしてください。ネット上で配られているROMのダウンロードは、多くの国で違法です。
- 国や地域によっては、ご自分のゲームからのデータの取り出しや変換にも制限があります。お住まいの地域の法律に従ってください。
- **ROMの入手先は案内しません。** 質問・リンク・ファイルの受け渡しもお断りします。
- **できた `sbchars.pak` の中身はゲームのデータです。配布・共有・販売はしないでください。**
- エミュレーターは、このデータがなくても元の4人で普通に遊べます。

## 必要なファイル

同じフォルダに置きます（名前はMAMEのもの）。

- `spikeofe.zip`（親セットと分かれている場合は `spikeout.zip` も）
- `spkrbtl.zip`
- `gds-0005.chd`（`spkrbtl` フォルダの中でも可）

## 使い方

1. `SBCharMaker.exe` を上のファイルと同じフォルダに置いて、ダブルクリックします。インターネットにつないでおいてください。
2. Discord サーバー「ポン美」のメンバーだけが使えます。Discord のログインを求められたら、ブラウザーでログインします（近くにエミュレーターのログインがあれば、それを使います）。
3. 同じフォルダに `sbchars.pak`（約120 MB）ができます。エミュレーターは次の起動から読み込みます。このファイルは**作ったPCでだけ使えます**。別のPCに移したときや、Windows を入れ直したときは、作り直してください。

**SBCharMaker とエミュレーターは、決まった組み合わせで使います。** Supermodel3-PonMi 20261231 からは **v16、v16.1、v16.2 のどれか**で作った `sbchars.pak` が必要です。前の版で作ったファイルがあると起動しません。反対に、20261230 までのエミュレーターは v16 以降で作ったファイルを読み込みません。v16 で作った人は、v16.2 で作り直すと、CHAMP の腰と、BULLET と RUDOLF の首のすき間がなくなります。v16.1 で作ったファイルは v16.2 と中身が同じなので、作り直しはいりません。

`sbchars.pak` を消せば元の4人に戻ります。リンクプレイは、**データがある人どうし、またはない人どうし**でつながります。ある人とない人は、つながりません（データを使わない部屋に入るときは、`sbchars.pak` を別のフォルダに移してください）。

---

## English

Makes `sbchars.pak`, the data for 12 additional characters, JUNIOR and AKEMI in Spikeout Final Edition on Supermodel3-PonMi, **from your own ROMs, on your own PC**.

**No game data, ROM or key is included.** At the start it connects to Discord and to our authentication server, for the Discord login and to check that it may be used. Your ROMs and the data made are not sent.

- Use only data from games you legally own. Downloading ROMs shared on the internet is illegal in many countries, and extracting or converting data may be restricted where you live. Follow your local law.
- We do not say where to get ROMs. Please do not ask for, link to or share them.
- `sbchars.pak` contains game data: **do not distribute, share or sell it.**
- The emulator works without it, with the game's own four characters.

Put `SBCharMaker.exe` in the folder with `spikeofe.zip` (and `spikeout.zip` if your set is split), `spkrbtl.zip` and `gds-0005.chd` (MAME's names; the CHD may be in a `spkrbtl` folder), and double-click it. An internet connection and a Discord login (in your browser) are needed, and only members of our Discord server can use it. The file works **only on the PC it was made on**: make it again on another PC or after reinstalling Windows. **SBCharMaker and the emulator must match:** Supermodel3-PonMi 20261231 and later need a `sbchars.pak` made with **v16, v16.1 or v16.2** and do not start with an older one; versions up to 20261230 do not read a file made with v16 or later. Make a v16 file again with v16.2 to close the gaps at CHAMP's waist and at BULLET's and RUDOLF's neck. A file made with v16.1 has the same contents as one made with v16.2: no need to make it again. In link play, players with the file can join each other, and so can players without it; a player with it and one without it cannot. To join a room without the characters, move `sbchars.pak` to another folder.

## License / ライセンス

無償で使えます。`SBCharMaker.exe` の再配布・改造・販売はしないでください。**プログラムの解析（リバースエンジニアリング）はしないでください。不正アクセスは直ちに通知され、解除キーは変更されます。**無保証です。使っているライブラリのライセンスは THIRD_PARTY.txt にあります。

Free to use. Please do not redistribute, modify or sell `SBCharMaker.exe`. **Please do not reverse engineer the program. Unauthorized access is reported immediately, and the unlock key is changed.** No warranty. Licenses of the libraries in it: THIRD_PARTY.txt.
