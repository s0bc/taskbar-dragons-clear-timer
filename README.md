# Clear Timer for TASK BAR & DRAGONS

「タスクバー＆ドラゴンズ」のクリアタイムを、画面を見て自動で測るWindows用ツールです。無料・非公式です。

An unofficial, free Windows tool that times your TASK BAR & DRAGONS clears by watching the screen. **[English below](#english)**

![クリアタイムを自動で記録](images/top_ja.png)

*画像の数字と編成は見本です。*

## ダウンロード

**[最新版をダウンロード](../../releases/latest)** を開き、**Assets** の `TaskBarDragonsClearTimer-1.4.3.zip` を選んでください。「Source code」のほうにツールは入っていません。

1. zipを展開して、フォルダごと好きな場所に置きます。
2. ゲームを開いてから `TaskBarDragonsClearTimer.exe` を開きます。
3. 右下の「計測開始」か F8 キーを押して、いつもどおり周回します。

すでに使っている方は、[更新のしかた](#更新のしかた)を見てください。

Windows 10（1903以降）と Windows 11 が対象です（動作を確かめたのは Windows 11 です）。インストールは要りません。消すときはフォルダごと消してください。

## 安全性について

**このツールに、ウイルスやマルウェアは含まれていません。** 広告、利用状況の収集、個人情報の送信もありません。

- 公開前に Windows Defender で検査し、脅威は見つかりませんでした。
- インターネットには接続しません。
- 管理者権限は求めません。
- ソースコードは公開していません。

### 「WindowsによってPCが保護されました」と出たとき

個人制作のツールで電子署名を付けていないため、この表示や、ウイルス対策ソフトの警告が出ることがあります。無理に開かず、次の方法でファイルを確かめてから、使うかどうかを決めてください。

1. このページの Releases から取ったファイルか確かめます。ほかの場所で配られているファイルの安全は保証できません。
2. PowerShellで次を実行し、[リリースの説明](../../releases/latest)にあるSHA-256と同じか見比べます。大文字と小文字の違いは関係ありません。

   ```powershell
   Get-FileHash .\TaskBarDragonsClearTimer-1.4.3.zip
   ```
3. 気になる方は、[VirusTotal](https://www.virustotal.com/) などでも検査してください。

## できること

### タイムの記録

1周ごとのクリアタイムを自動で記録し、最速・平均・最速との差を出します。DLC（バトルスピードアップ）のあり・なし、ハード・ノーマルも見分けます。記録はツールを閉じても残ります。

![タイムの画面](images/time_ja.png)

### 編成画像

ゲームでモンスターの詳細を順に開くと、編成と装備の値が1枚の画像にまとまります。装備の値は、スロットにカーソルを合わせると読み取ります。

![編成画像の見本](images/team.png)

### 統計

1時間あたりの周回数・EXP・ゴールド・卵・宝箱を集計します。リスタートした周も数えます。

![統計の画面](images/stats_ja.png)

### 録画とリプレイバッファ

戦闘画面だけを、1戦ごとにMP4で保存します。リプレイバッファをオンにすると、最速を更新した周だけが残ります。画質は480pから1440pまで選べ、ゲームの音だけを入れるか、音なしにできます。

動画の形は、設定の「動画の余白」で選べます。

- **16:9（余白あり）**: 上下に余白を足した形です。Xに上げるときはこちらを選び、画質を1080p以下にしてください。
- **余白なし**: 戦闘画面とタイムだけの細長い動画です。Xは細長すぎる動画を受け付けないので、そのままでは上げられません。

![録画の画面](images/record_ja.png)

### 編成つきの動画

編成を取り込んでから、編成の画面で保存した動画を選ぶと、編成と合わせた動画を作れます。元の動画はそのまま残ります。

- **編成つきのX用動画**（下の画像の左）: 余白の所に編成と装備の値を入れた、16:9の動画です。
- **編成画像とまとめる**（下の画像の右）: 戦闘画面の下に編成を大きく並べた、縦長の動画です。最後の場面の画像も一緒に保存します。

![編成つきの動画の見本。左が編成つきのX用動画、右が編成画像とまとめた動画](images/video_team.png)

### 小さい表示とキー

小さい表示のままでも、計測・録画・リプレイバッファを切り替えられます。F8（計測）と F9（録画）は、ゲーム中でもほかのアプリを使っていても効きます。

<img src="images/mini_ja.png" alt="小さい表示" width="440">

<details>
<summary>設定の画面を見る</summary>

![設定の画面](images/settings_ja.png)

</details>

## 更新のしかた

すでに使っている方は、ツールの中から新しい版に入れ替えられます。記録・設定・動画・編成画像はそのまま残ります。自動では更新されません。

1. [最新版](../../releases/latest)を開き、**Assets** の `TaskBarDragonsClearTimer-1.4.3.zip` をダウンロードします。展開は要りません。
2. 今使っているツールを開きます。計測中なら「計測終了」を押して止めます。
3. 上の「設定」を開き（画像の1）、下へスクロールして「更新」の「新しい版を選ぶ」を押します（画像の2）。
4. ダウンロードしたzipを選んで「開く」を押します。zipをツールの窓に落としても同じです。
5. 「1.4.3に更新して、開き直します。」と出たら「OK」を押します。
6. ツールが自動で開き直し、「1.4.3に更新しました。」と出たら完了です。今の版の番号は、「新しい版を選ぶ」の右で確かめられます。

![設定を開き、「新しい版を選ぶ」を押す](images/update_ja.png)

### うまくいかないとき

| 表示や状態 | すること |
|---|---|
| 「今の版と同じか、古い版です。」 | すでに新しい版です。zipの番号も確かめてください。 |
| 「このツールのファイルではありません。」 | 「Source code」を選んでいないか確かめ、`TaskBarDragonsClearTimer-` で始まるzipを選びます。 |
| 「保存できませんでした。」 | 書き込めない場所に置いている可能性があります。下の手作業で入れ替えます。 |

### 手作業で入れ替えるとき

1. ツールを閉じます。
2. 新しいzipを展開します。
3. 中の `TaskBarDragonsClearTimer.exe` を、今使っているフォルダに上書きします。`records.csv`（記録）と `settings.txt`（設定）は消さないでください。
4. 上書きした `TaskBarDragonsClearTimer.exe` を開きます。

### 前の版に戻すとき

前の版は、ツールの中から更新したときだけ `old` フォルダに残ります。ツールを閉じて `old` の中のexeを元のフォルダに移し、名前を `TaskBarDragonsClearTimer.exe` に変えて上書きしてください。`old` の中で直接開くと、記録は表示されません。

## 使う前に読んでください

### AIで作っています

プログラム、画面、説明文は、AI（Anthropic社のClaude）で作りました。企画・指示・動作の確認は制作者がしています。

### ゲームへの影響と利用規約

このツールは、画面に映っているものを撮影して測るだけです。

| すること | しないこと |
|---|---|
| ゲーム画面の撮影 | ゲームのメモリの読み取り（メモリキャプチャ） |
| カーソル位置と右クリックの確認（編成を取り込むとき） | ゲームのファイルの読み書き、改造 |
| ゲームの音の録音（音ありで録画するとき） | ゲームの自動操作 |
| 自分のフォルダへの保存（書き込めない場所では「ドキュメント」） | 通信の読み取り、インターネットへの接続 |

ゲームを改造したり、有利に進めたりする機能はありません。そのため、利用規約で禁止されているチートや自動化のツールには当たらないと考えています。

ただし、これは制作者の見解です。ツールが規約に合うかどうかは、運営会社に確認していません。使えるかどうかの最終的な判断は運営会社にあります。心配な方は使用を控えてください。

### タイムの精度

- 画面のコマから決めるため、誤差が残る周があります。正しいタイムが分かっている109戦を、30〜60FPS・画面の更新間隔・コマ抜けなどの条件を変えて1,308回測った検査では、1,307回を記録でき、ずれは平均0.004秒、88%が0.01秒以内、99%が0.04秒以内でした。1周ごとの誤差は統計の「1周ずつの記録」に出ます。
- 自信のない周には「要確認」が付き、最速と平均に入りません。
- DLCあり・なしの換算は、1.25倍で計算した値です。
- 開いてすぐの1周目は、記録できないか「要確認」になることがあります。ゲームの表示を0.75倍にすると「要確認」が増えます。
- 戦闘中にバトル画面を動かしても測り続けます。決着の直前に動かした周と、途中で大きさを変えた周は「要確認」になります。
- ゲームの速さが普段と違う周は記録しません。ただし、すべての不正を見抜けるわけではありません。

### 集計の限界

- リスタートした周のEXPとゴールドは、同じステージで読んだ結果か、ほかのステージの結果や装備から分かる上乗せから計算します。装備を変えたら、一度は結果を最後まで出してください。
- 卵と宝箱は、戦闘画面の上に出る残り数から数えます。残り数が隠れて読めなかった周は「不明」とし、平均に入れません。

### 確認した環境

Windows 11 と日本語表示のゲームで確かめました。ほかの環境や言語では、ステージ名や装備の値を正しく読めないことがあります。

### 責任と共有

- 動画と編成画像にはゲームの画面が入ります。公開するときは、ゲームの規約に従ってください。
- 無保証です。使って起きた損害の責任は負えません。
- 紹介するときは、ファイルを配り直さず、このページのリンクを使ってください。

## 不具合の報告

[Issues](../../issues) に、Windowsの版、ゲームの表示の大きさ、起きたことを書いてください。スクリーンショットに個人情報が写っていないか、確かめてから載せてください。

## 権利

ゲームの画像・名称などの権利は GungHo Online Entertainment, Inc. に帰属します。© GungHo Online Entertainment, Inc.

このツールは同社とは関係のない個人制作の非公式ツールです。このページの画像には、紹介のためにゲームの画面が写っています。運営会社から求められたときは公開をやめます。

文字の一部に RocknRoll One（The RocknRoll Project Authors、SIL Open Font License 1.1）を使っています。

---

## English

This tool watches the game on your screen and times every run for you. It's free and unofficial.

![Automatic clear times](images/top_en.png)

*The numbers and team shown are samples.*

### Download

**[Get the latest version](../../releases/latest)** and pick `TaskBarDragonsClearTimer-1.4.3.zip` under **Assets**. The "Source code" files don't contain the tool.

1. Unzip it and put the folder anywhere you like.
2. Open the game, then open `TaskBarDragonsClearTimer.exe`.
3. Click **Start** at the bottom right, or press F8, and play as usual.

Already using it? See [How to update](#how-to-update).

Made for Windows 10 (1903 or later) and Windows 11, though I've only tested it on Windows 11. There's nothing to install. To remove it, delete the folder.

### Is it safe?

**This tool contains no viruses or malware.** It also has no ads, no tracking, and never sends your personal information anywhere.

- It was scanned with Windows Defender before release, with no threats found.
- It never connects to the internet.
- It doesn't ask for administrator rights.
- The source code isn't public.

#### If you see "Windows protected your PC"

This is a hobby project and the file isn't code-signed, so Windows or your antivirus may show a warning. Don't force it open. Check the file first, then decide whether to run it.

1. Make sure you downloaded it from Releases on this page. I can't vouch for copies shared anywhere else.
2. Run this in PowerShell and compare the result with the SHA-256 in the [release notes](../../releases/latest). Upper and lower case don't matter.

   ```powershell
   Get-FileHash .\TaskBarDragonsClearTimer-1.4.3.zip
   ```
3. If you'd like to be extra sure, scan it with a service such as [VirusTotal](https://www.virustotal.com/).

### What it does

#### Clear times

Times every run automatically and shows your best, your average, and how far off your best you were. It tells apart runs with and without the Battle Speed Up DLC, and Hard from Normal. Your records are kept when you close the tool.

![Time screen](images/time_en.png)

#### Team image

Open your monsters' details one by one in the game, and your team and gear go into a single image. Hover over a slot to read the gear's value. The sample below was made with the game in Japanese.

![Sample team image](images/team.png)

#### Stats

Works out runs, EXP, gold, eggs and chests per hour, including runs you restart.

![Stats screen](images/stats_en.png)

#### Recording and replay buffer

Saves just the battle, one MP4 per run. With the replay buffer on, only the runs that beat your fastest time are kept. Choose a quality from 480p to 1440p, with the game's own sound or no sound.

Pick the shape of the video under **Video margins** in Settings.

- **16:9 with margins** adds bars above and below the battle. Use this for X, at 1080p or lower.
- **No margins** keeps just the battle and the time in a long, narrow video. X rejects videos that narrow, so you can't post these as they are.

![Recording screen](images/record_en.png)

#### Videos with your team

Capture your team, then pick a saved video on the Team page to combine the two. The original video is kept.

- **Video for X with team** (left below) puts your team and gear in the margin of a 16:9 video.
- **Join with team image** (right below) shows the team in large size under the battle in a tall video. It also saves a picture of the final moment.

![Sample videos with a team. Left: Video for X with team. Right: Join with team image](images/video_team.png)

#### Compact view and hotkeys

You can switch timing, recording and the replay buffer from the compact view. F8 (timing) and F9 (recording) work in the game and in any other app.

<img src="images/mini_en.png" alt="Compact view" width="440">

<details>
<summary>Show the settings screen</summary>

![Settings screen](images/settings_en.png)

</details>

### How to update

If you already have the tool, you can switch to the new version from inside it. Your runs, settings, videos and team images are kept. It doesn't update by itself.

1. Open the [latest release](../../releases/latest) and download `TaskBarDragonsClearTimer-1.4.3.zip` under **Assets**. You don't need to unzip it.
2. Open the tool you're using now. If it's timing, stop it first.
3. Open **Settings** (1 in the picture), scroll down to **Update**, and click **Choose new version** (2).
4. Pick the zip you downloaded and click **Open**. Dropping the zip on the tool's window works too.
5. When you see "Update to 1.4.3 and reopen.", click **OK**.
6. The tool reopens by itself. You're done when it says "Updated to 1.4.3." The version number is shown next to **Choose new version**.

![Open Settings, then click Choose new version](images/update_en.png)

#### If it doesn't work

| What you see | What to do |
|---|---|
| "It is the same version or older." | You already have the new version. Check the number on the zip too. |
| "This is not a file of this tool." | Make sure you didn't pick "Source code". Choose the zip that starts with `TaskBarDragonsClearTimer-`. |
| "Could not save." | The tool may be in a folder it can't write to. Replace it by hand, as below. |

#### Replacing it by hand

1. Close the tool.
2. Unzip the new version.
3. Copy its `TaskBarDragonsClearTimer.exe` over the one in your current folder. Don't delete `records.csv` (your runs) or `settings.txt`.
4. Open the `TaskBarDragonsClearTimer.exe` you just copied.

#### Going back to the previous version

The previous version is kept in the `old` folder, but only if you updated from inside the tool. Close the tool, move the exe from `old` back to the main folder, and rename it to `TaskBarDragonsClearTimer.exe`, replacing the current one. If you open it inside `old`, your runs won't show up.

### Please read before using it

#### Made with AI

The code, the design and the text were all made with AI (Claude by Anthropic). I came up with the idea, directed the work and tested it in the game.

#### The game and its terms of service

This tool only captures and measures what's on your screen.

| It does | It doesn't |
|---|---|
| Capture the game window | Read the game's memory |
| Check your cursor position and right-clicks (while capturing a team) | Read, change or mod the game's files |
| Record the game's sound (when recording with sound on) | Play or control the game for you |
| Save files in its own folder (or in Documents if it can't write there) | Read network traffic or connect to the internet |

It has no features that modify the game or give you an advantage. For that reason, I don't believe it counts as a cheat or automation tool, which the game's terms prohibit.

That's my own view, though. I haven't checked with the publisher whether the tool itself fits the terms, and they haven't endorsed it. Whether it's allowed is ultimately their call, so if you're unsure, please don't use it.

#### How accurate it is

- Times come from video frames, so some runs will be slightly off. I tested it with 1,308 measurements of 109 battles whose exact times were known, at 30 to 60 FPS, with different screen refresh rates and with dropped frames. It recorded 1,307 of them. Times were off by 0.004 s on average; 88% were within 0.01 s and 99% within 0.04 s. The margin for each run is listed under Stats > Every run.
- Runs it isn't sure about are marked "Check" and left out of your best and average.
- The with-DLC and without-DLC times are converted using a 1.25x speed difference.
- The first run after you open it may be missed or marked "Check". You'll also see "Check" more often with the game at 0.75x size.
- You can move the battle view mid-battle and it keeps timing. Runs where you moved it just before the end, or changed its size, are marked "Check".
- It skips runs where the game isn't running at its normal speed, but it can't catch every kind of cheating.

#### Limits on the stats

- For runs you restart, EXP and gold are worked out from results already read on that stage, or from the bonus seen on other stages or in your gear. If you change gear, let the results play out once.
- Eggs and chests are counted from the counters above the battle. If something covers them, that run's drops are "unknown" and left out of the average.

#### Tested on

Windows 11, with the game in Japanese. On other setups or languages, it may misread stage names or gear stats.

#### Responsibility and sharing

- Clips and team images contain game footage, so follow the game's terms if you share them.
- It comes with no warranty. I'm not responsible for any damage from using it.
- If you want to share it, please link to this page instead of re-uploading the file.

### Reporting a problem

Open an [issue](../../issues) with your Windows version, the display size you use in the game, and what happened. Check your screenshots for personal information before posting them.

### Credits

All game images and names belong to GungHo Online Entertainment, Inc. © GungHo Online Entertainment, Inc.

This is an unofficial fan project with no connection to the company. The pictures on this page show the game only to introduce the tool. I'll take it down if the publisher asks.

Some text uses the font RocknRoll One (The RocknRoll Project Authors, SIL Open Font License 1.1).
