# SBCharMaker

*(English below)*

Supermodel3-PonMi の「Spikeout Final Edition」に追加キャラクター12人と JUNIOR、AKEMI を出すためのデータ `sbchars.pak` を、**ご自分のROMから、ご自分のPCの中で**作るツールです。

**ゲームのデータ・ROM・鍵は、このツールに一切入っていません。インターネットとの通信もしません。**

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

1. `SBCharMaker.exe` を上のファイルと同じフォルダに置いて、ダブルクリックします。
2. 同じフォルダに `sbchars.pak`（約120 MB）ができます。エミュレーターは次の起動から読み込みます。

**SBCharMaker とエミュレーターは、決まった組み合わせで使います。** Supermodel3-PonMi 20261229 には **v16** で作った `sbchars.pak` が必要です。前の版で作ったファイルは読み込まれません。反対に、20261228 までのエミュレーターは v16 のファイルを読み込みません（v15.1 を使ってください）。

`sbchars.pak` を消せば元の4人に戻ります。リンクプレイは、**データがある人どうし、またはない人どうし**でつながります。ある人とない人は、つながりません（データを使わない部屋に入るときは、`sbchars.pak` を別のフォルダに移してください）。

---

## English

Makes `sbchars.pak`, the data for 12 additional characters, JUNIOR and AKEMI in Spikeout Final Edition on Supermodel3-PonMi, **from your own ROMs, on your own PC**.

**No game data, ROM or key is included, and the program does not use the network.**

- Use only data from games you legally own. Downloading ROMs shared on the internet is illegal in many countries, and extracting or converting data may be restricted where you live. Follow your local law.
- We do not say where to get ROMs. Please do not ask for, link to or share them.
- `sbchars.pak` contains game data: **do not distribute, share or sell it.**
- The emulator works without it, with the game's own four characters.

Put `SBCharMaker.exe` in the folder with `spikeofe.zip` (and `spikeout.zip` if your set is split), `spkrbtl.zip` and `gds-0005.chd` (MAME's names; the CHD may be in a `spkrbtl` folder), and double-click it. **SBCharMaker and the emulator must match:** Supermodel3-PonMi 20261229 needs a `sbchars.pak` made with **v16** and does not read an older one; versions up to 20261228 do not read a v16 file (use v15.1 for them). In link play, players with the file can join each other, and so can players without it; a player with it and one without it cannot. To join a room without the characters, move `sbchars.pak` to another folder.

## License / ライセンス

無償で使えます。`SBCharMaker.exe` の再配布・改造・販売はしないでください。無保証です。使っているライブラリのライセンスは THIRD_PARTY.txt にあります。
SEGA とは関係のない、非公式のファン制作物です。ゲーム名と商標は各権利者のものです。

Free to use. Please do not redistribute, modify or sell `SBCharMaker.exe`. No warranty. Licenses of the libraries in it: THIRD_PARTY.txt.
An unofficial fan project, not affiliated with or endorsed by SEGA. Game titles and trademarks belong to their owners.
