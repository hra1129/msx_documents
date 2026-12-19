# MSXメモリアクセスコーディング

## いつ使うか

- 他スロットの ROM/RAM を読み書き・コールしたいとき（スロット切替、インタースロットコール）。
- メモリマッパー対応 RAM のセグメントを確保して大容量 RAM を使いたいとき。
- メガROM（ASCII8K/16K、Konami系、Panasonic、ASCII16X）のバンク切替コードを書くとき。
- ROM カートリッジ用プログラム（16KB ROM／メガROM）を作るとき。
- 自分がいるスロット、Page2/Page3 の RAM スロットを検出したいとき。

用語の統一（資料により呼称が揺れるため本書の流儀で固定する）:

| 対象 | 呼び名 |
|---|---|
| スロットが出現する 16KB 領域 | Page0〜Page3 |
| メモリマッパーの 16KB 単位 | Segment#N |
| メガROM の 8KB/16KB 単位のアドレス範囲 | BANK0〜BANK7 |
| BANK に出現させる ROM の断片 | BANK#N |

## 核心知識

### アドレス空間とスロット

- Z80 の 64KB 空間は 16KB 単位の Page0(0000h-3FFFh)／Page1(4000h-7FFFh)／Page2(8000h-BFFFh)／Page3(C000h-FFFFh) に分かれる。各 Page に基本スロット#0〜#3 のいずれかを出現させる。
- 基本スロットはさらに拡張スロット#0〜#3 に拡張できる（表記 SLOT#X-Y）。全基本スロット拡張時で最大 1MB。
- 一般に SLOT#1／SLOT#2 がカートリッジスロット。ただしプログラム上のスロット#と本体刻印が一致しない機種もある。

### 基本スロット選択レジスタ（I/O A8h、読み書き可）

| bit | 意味 |
|---|---|
| 1-0 | Page0 に出現する基本スロット# |
| 3-2 | Page1 に出現する基本スロット# |
| 5-4 | Page2 に出現する基本スロット# |
| 7-6 | Page3 に出現する基本スロット# |

BASIC から OUT で直接切り替えると BASIC 自身を見失って暴走する。機械語でも原則 BIOS ルーチン経由で切り替える。

### 拡張スロット選択レジスタ（そのスロットの FFFFh、メモリマップド）

- 拡張された基本スロットごとに 1 つ存在し、そのスロットを Page3 に出現させたとき FFFFh に現れる。ビット配置は基本スロット選択レジスタと同じ（Page ごとに 2bit）。
- **読み出すと全ビット反転した値が返る**。BIOS はこの性質で拡張の有無を判定する。
- Page3 は FFFEh までしか実メモリとして使えない（FFFFh はこのレジスタに占有される）。

### スロット指定値（RDSLT/WRSLT/CALSLT/ENASLT 共通フォーマット）

| bit | 意味 |
|---|---|
| 7 | 拡張スロット有無フラグ（1=拡張あり） |
| 6-4 | 常に 0 |
| 3-2 | 拡張スロット# |
| 1-0 | 基本スロット# |

例：SLOT#3-2 → 1000_1011b = 8Bh。bit7 と基本スロット#は `(EXPTBL + 基本スロット#)` の値をそのまま使うのが定石。

### 主要ワークエリア

| アドレス | 名前 | 内容 |
|---|---|---|
| FCC1h〜FCC4h | EXPTBL | 基本スロット#0〜#3 の拡張有無。bit7=1 で拡張あり。FCC1h は MAIN-ROM のスロット#も兼ねる |
| FCC5h〜FCC8h | SLTTBL | 各基本スロットの拡張スロット選択レジスタのシャドウ |
| F341h〜F344h | RAMAD0〜RAMAD3 | Page0〜3 の RAM スロット#（ディスク BIOS 初期化後に有効） |
| FC4Ah | HIMEM | BIOS ワークエリア下限。ROM プログラムの SP 初期値に使う |
| FB20h | HOKVLD | bit0=1 で拡張 BIOS 存在 |

MAIN-ROM のスロットは決め打ちせず必ず FCC1h を読む（バージョンアップアダプタ装着時は SLOT#0 以外になり得る）。

### スロット関連 BIOS ルーチン（MAIN-ROM）

| ルーチン | アドレス | 機能 | 入力 | 出力／破壊 |
|---|---|---|---|---|
| RDSLT | 000Ch | 指定スロットの 1byte 読出し | A=スロット指定値, HL=アドレス | A=読んだ値／AF,BC,DE 破壊 |
| WRSLT | 0014h | 指定スロットへ 1byte 書込み | A=スロット指定値, HL=アドレス, E=値 | AF,BC,D 破壊 |
| CALSLT | 001Ch | インタースロットコール | IY 上位8bit=スロット指定値, IX=アドレス | 呼出先による |
| ENASLT | 0024h | Page を指定スロットへ切替 | A=スロット指定値, H の上位2bit=Page | **割込み禁止のまま戻る**／全レジスタ破壊 |
| CALLF | 0030h | インタースロットコール（RST 30h 可） | 直後に DB スロット指定値, DW アドレス | 呼出先による |

- RDSLT/WRSLT は HL の上位2bit の Page だけを切替えて 1byte アクセスし、元に戻す。低速なのでバラ読み専用。
- ENASLT は切替えたまま戻る。頻繁に同じスロットを触る場合は ENASLT で切り替えてまとめて処理し、最後に戻す方が速い。
- MSX-DOS 動作中（全 Page RAM）でも Page0 の BIOS エントリは同アドレスで使えるので、CALSLT で MAIN-ROM を呼べる。

### メモリマッパー対応 RAM

- 16KB 単位の Segment#0〜 を各 Page に自由に出現させる RAM。最小 64KB（4 セグメント）。複数スロットに存在でき、最大容量のもの（turboR では内蔵 SLOT#3-0）がプライマリマッパー、残りがセカンダリマッパー。
- セグメント選択レジスタ（全マッパー共通、**書込み専用・読出し禁止**）:

| I/O | 対象 |
|---|---|
| FCh | Page0 のセグメント |
| FDh | Page1 のセグメント |
| FEh | Page2 のセグメント |
| FFh | Page3 のセグメント |

- 複数マッパーがあっても I/O アドレスは共通で、書くと**全マッパーが同時に**切り替わる。個別には切り替えられない（どのマッパーを見るかはスロット切替で決める）。
- マッパー対応 BIOS は起動時に Page0=Seg3, Page1=Seg2, Page2=Seg1, Page3=Seg0 に初期化する。MSX1 では初期化されない。初期値を当てにしない。
- 存在しないセグメント#を指定した挙動は不定（上位ビット無視でラップすることが多い）。範囲外指定はしない。

### マッパーサポートルーチン（拡張 BIOS、提供は MSX-DOS2／Nextor）

存在確認とジャンプテーブル取得の手順:

1. HOKVLD(FB20h) の bit0 が 0 なら拡張 BIOS 自体が無い。
2. A=0, D=4（デバイス番号）, E=1 で EXTBIO(FFCAh) を CALL。A が 0 のままならサポートルーチン無し。0 以外なら HL にマッパー情報テーブルのアドレスが返る。
3. A=0, D=4, E=2 で EXTBIO を CALL すると HL にジャンプテーブル（JP 命令 16 個＝48byte）のアドレスが返る。RAM へコピーして使う。

ジャンプテーブル（コピー先相対オフセット）:

| Offset | 名前 | 機能 | 入力 → 出力 |
|---|---|---|---|
| +00h | ALL_SEG | セグメント確保 | A=0:ユーザー／1:システム, B=確保元指定 → Cy=0 成功、A=セグメント#, B=スロット# |
| +03h | FRE_SEG | セグメント解放 | A=セグメント#, B=スロット#（ALL_SEG の戻り値）→ Cy=0 成功 |
| +06h | RD_SEG | 1byte 読出し | A=セグメント#, HL=アドレス（上位2bit無効）→ A=値。他レジスタ保存、**割込み禁止で戻る** |
| +09h | WR_SEG | 1byte 書込み | A=セグメント#, HL=アドレス, E=値。A 破壊、他保存、**割込み禁止で戻る** |
| +0Ch | CAL_SEG | セグメント間コール | IY 上位8bit=セグメント#, IX=アドレス → AF,BC,DE,HL,IY が返値 |
| +0Fh | CALLS | セグメント間コール | CALL の直後に DB セグメント#, DW アドレス |
| +12h | PUT_PH | Page のセグメント変更 | H 上位2bit=Page, A=セグメント#。全レジスタ保存 |
| +15h | GET_PH | Page のセグメント取得 | H 上位2bit=Page → A=セグメント# |
| +18h | PUT_P0 | Page0 変更 | A=セグメント# |
| +1Bh | GET_P0 | Page0 取得 | → A=セグメント# |
| +1Eh | PUT_P1 | Page1 変更 | A=セグメント# |
| +21h | GET_P1 | Page1 取得 | → A=セグメント# |
| +24h | PUT_P2 | Page2 変更 | A=セグメント# |
| +27h | GET_P2 | Page2 取得 | → A=セグメント# |
| +2Ah | PUT_P3 | **何もしない**（Page3 は切替不可） | — |
| +2Dh | GET_P3 | Page3 取得（常に 0 が返る） | → A=0 |

- ALL_SEG の B レジスタ：bit7=拡張有無, bit3-2=拡張スロット#, bit1-0=基本スロット#（基準マッパー）＋ bit6-4 で確保方針（000=基準から, 001=基準以外から, 010=基準→他, 011=他→基準）。B=0 でプライマリから確保。
- ユーザーセグメントは小さい番号から、システムセグメントは大きい番号から割当て。ユーザーセグメントはプログラム終了時に自動解放、システムセグメントは解放されない（常駐用）。
- RD_SEG/WR_SEG は内部で Page2 を切り替える。PUT_Pn 系はレジスタ書込み＋ワーク記憶だけの高速処理で、連続アクセスはこちらを使う。

マッパー情報テーブル（1 マッパー＝8byte、スロット#=0 のエントリが終端）:

| Offset | 内容 |
|---|---|
| +0 | マッパー RAM のスロット#（ENASLT 形式） |
| +1 | セグメント総数（4〜255、プライマリは 8〜255） |
| +2 | 未使用セグメント数 |
| +3 | システム割当て済みセグメント数（プライマリは DOS2 が使うため最低 6、turboR は 10） |
| +4 | ユーザー割当て済みセグメント数 |
| +5〜+7 | 予約（0） |

### メガROM バンク切替レジスタ（すべてメモリマップド・書込み専用、読むと ROM 内容が返る）

#### ASCII-8K（8KB×4バンク、全レジスタが Page1 内。最大 2MB）

| BANK（範囲） | 書込みアドレス | 初期値 |
|---|---|---|
| BANK0 (4000h-5FFFh) | 6000h-67FFh | BANK#0 |
| BANK1 (6000h-7FFFh) | 6800h-6FFFh | BANK#0 |
| BANK2 (8000h-9FFFh) | 7000h-77FFh | BANK#0 |
| BANK3 (A000h-BFFFh) | 7800h-7FFFh | BANK#0 |

#### ASCII-16K（16KB×2バンク、全レジスタが Page1 内。最大 4MB）

| BANK（範囲） | 書込みアドレス | 初期値 |
|---|---|---|
| BANK0 (4000h-7FFFh) | 6000h-67FFh | BANK#0 |
| BANK1 (8000h-BFFFh) | 7000h-77FFh | BANK#0 |

#### Konami VRC（8KB×4バンク、各バンク自身の範囲内に書く。最大 512KB）

| BANK | 書込みアドレス | 初期値 |
|---|---|---|
| BANK0 (4000h-5FFFh) | なし（BANK#0 固定） | BANK#0 |
| BANK1 (6000h-7FFFh) | 6000h-7FFFh | BANK#1 |
| BANK2 (8000h-9FFFh) | 8000h-9FFFh | 不定 |
| BANK3 (A000h-BFFFh) | A000h-BFFFh | 不定 |

#### Konami SCC（8KB×4バンク、各バンク自身の範囲内に書く。最大 512KB）

| BANK | 書込みアドレス | 初期値 |
|---|---|---|
| BANK0 (4000h-5FFFh) | 5000h-57FFh | BANK#0 |
| BANK1 (6000h-7FFFh) | 7000h-77FFh | BANK#1 |
| BANK2 (8000h-9FFFh) | 9000h-97FFh | BANK#2 |
| BANK3 (A000h-BFFFh) | B000h-B7FFh | BANK#3 |

- BANK2 に 3Fh(63) を書くと BANK2 に SCC 音源レジスタ空間（9800h〜）が出現し、BANK#63 そのものは BANK2 に出せない（他バンクで使う）。

#### Konami SCC-I（スナッチャー系サウンドカートリッジ、DRAM 搭載）

- バンク切替は Konami SCC と同一。BFFEh/BFFFh に動作モードレジスタ（書込み専用、実体1byte、初期値 00h）：bit4=0 でバンク/SCC レジスタアクセス、bit4=1 で搭載 RAM への書込み許可。
- 互換モードでは SCC レジスタは BANK2 の BANK#63、固有モードでは BANK3 の BANK#128（bit7=1 の値）に出現する。モードレジスタのアドレスもモードで異なるので混同しない。

#### Panasonic（本体 SLOT#3-3 内蔵、8KB×8バンク、バンク番号 9bit＝最大 4MB）

- Page0/Page3 もミラーでなく独立バンク。下位8bit レジスタは 6000h〜7FEFh に 1KB 刻み（BANK0,1,2,3,4,6,5,7 の順＝**BANK5 と BANK6 が入れ替わっている**）。上位1bit は 7FF8h に集約、読出し用 7FF0h〜7FF7h とモードレジスタ 7FF9h は有効化ビットを立てないとアクセスできない。FS-A1WX/WSX では 7FF8h は無いとされる。

#### ASCII16X（ASCII-16K 拡張、FlashROM、最大 64MB）

- バンクレジスタは BANK0=6000h-6FFFh、BANK1=7000h-7FFFh で全 Page にミラー。バンク番号は 12bit：データが下位8bit、**書込みアドレスの A11-A8 が上位4bit**。
- ROM オフセット 0010h（アドレス 4010h）に文字列 "ASCII16X" を置くと openMSX(20.0〜) がタイプを自動判別する。

### ROM ヘッダ（Page1 先頭 4000h か Page2 先頭 8000h、Page1→Page2 の順に検索）

| Offset | サイズ | 名前 | 内容 |
|---|---|---|---|
| +00h | 2 | ID | "AB"（41h, 42h）固定 |
| +02h | 2 | INIT | 初期化／ゲームのエントリアドレス。無ければ 0 |
| +04h | 2 | STATEMENT | CALL 文拡張ルーチン。無ければ 0 |
| +06h | 2 | DEVICE | デバイス拡張ルーチン。無ければ 0 |
| +08h | 2 | TEXT | BASIC プログラム格納アドレス。無ければ 0 |
| +0Ah | 6 | RESERVED | 0 で埋める |

## コーディング作法

### RDSLT / WRSLT の定石

スロット指定値は EXPTBL から組む。SLOT#3-2 の 1234h を読む例：

```
		ld		hl, 0x1234
		ld		a, 0x8B			; SLOT#3-2（8=拡張あり, 3=基本, 2=拡張#）
		call	0x000C			; RDSLT → A=値（AF,BC,DE破壊）
```

任意の基本スロットについては `(FCC1h + 基本スロット#)` の bit7 を取り、基本スロット#／拡張スロット# と OR して作る。

### CALSLT で DOS から BIOS を呼ぶ

```
		ld		a, 1					; SCREEN1
		ld		iy, [0xFCC0]			; IY上位8bit = FCC1h の値（MAIN-ROMスロット）
		ld		ix, 0x005F				; CHGMOD
		call	0x001C					; CALSLT
```

（`LD IY,[FCC1h-1]` と書いて下位8bitを捨てる書き方もサンプルで使われる。）

### CALLF（RST 30h）はスロット値を実行時に埋める

```
		ld		a, [0xFCC1]				; MAIN-ROM スロット#
		ld		[call_slot], a
		ld		a, 1					; SCREEN1
		rst		0x30
call_slot:
		db		0x80
		dw		0x005F					; CHGMOD
```

RST 30h 復帰時の割込み状態は不定なので、復帰直後に EI して自分で割込み状態を確定させるのが通例。

### ENASLT でまとめてコピー（DOS から SLOT#1 の ROM 先頭8KB → Page2）

```
		ld		a, [0xFCC2]				; SLOT#1 の拡張有無
		and		a, 0x80
		or		a, 0x01					; SLOT#1（または SLOT#1-0）
		ld		h, 0x40					; Page1
		call	0x0024					; ENASLT（割込み禁止で戻る）
		ld		de, 0x8000
		ld		hl, 0x4000
		ld		bc, 0x2000
		ldir
		ld		a, [0xF342]				; RAMAD1 = Page1 の RAM スロット
		ld		h, 0x40
		call	0x0024					; 元に戻す
		ei
```

- 自分が実行中の Page は絶対に切り替えない。Page3 の切替も避ける（スタックと BIOS ワークがある）。
- ENASLT で Page3 をどうしても切り替える場合は、SP を Page3 以外へ移してから呼び、EI のタイミングに細心の注意を払う。

### マッパーサポートルーチンの初期化

```
hokvld	:= 0xFB20
extbio	:= 0xFFCA

mmap_init::
		ld		a, [hokvld]
		and		a, 1
		ret		z				; 拡張BIOS無し → Zf=1 で戻る
		xor		a, a
		ld		de, 0x0401		; D=4(マッパー), E=1(存在確認)
		call	extbio
		or		a, a
		ret		z				; サポートルーチン無し → Zf=1
		ld		[mmap_table_ptr], hl	; HL=マッパー情報テーブル
		xor		a, a
		ld		de, 0x0402		; E=2(ジャンプテーブル取得)
		call	extbio
		ld		de, mapper_jump_table
		ld		bc, 16 * 3
		ldir				; 48byte を RAM へコピー
		xor		a, a
		inc		a				; A=1, Zf=0 = 正常
		ret
```

コピー先は C9h(RET) で埋めた 48byte 領域を用意しておく（未初期化でも暴走しない）。

### セグメント確保とダイレクトページング

```
		xor		a, a				; ユーザーセグメント
		xor		b, b				; B=0 = プライマリマッパー
		call	mapper_all_seg
		jr		c, no_free_seg		; Cy=1 = 空きなし
		ld		[my_seg], a			; セグメント#
		ld		[my_slot], b		; スロット#（B=0で呼んだ場合は 0 が返る）
		; 使う前に ENASLT でそのスロットを対象 Page へ出し、PUT_Pn でセグメントを出す
		call	mapper_put_p2		; A=セグメント# を Page2 へ（全レジスタ保存）
		; 以後 8000h-BFFFh が確保セグメントとして読み書きできる
```

- 解放は FRE_SEG に「ALL_SEG が返した A と B」をそのまま渡す（呼出し時の B ではない）。
- DOS ファンクションの転送バッファにできるのはプライマリマッパーだけ。セカンダリへは一旦プライマリへ読んでから転送する。
- RD_SEG/WR_SEG はスタックを Page2 以外に置くこと（内部で Page2 を切り替える）。戻りは割込み禁止なので必要なら EI する。

### メガROM バンク切替（ASCII-8K の例）

```
bank1_sel	= 0x6800				; BANK1 のバンク選択レジスタ

		ld		a, 2				; BANK#2
		ld		[bank1_sel], a		; BANK1(6000h-7FFFh) に BANK#2 が出現
```

- ASCII 系のバンクレジスタは全部 Page1 にある。Page2 のバンク（BANK2/BANK3、ASCII-16K では BANK1）を切り替えるときも、Page1 にメガROM のスロットを出現させて書いてから戻す。
- Konami 系は対象バンク自身の範囲内アドレスへ書くだけでよい。ただし VRC の BANK2/BANK3 初期値は不定なので起動時に必ず初期化する。

### 16KB ROM カートリッジの最小構成

```
chput	= 0x00A2
himem	= 0xFC4A

		org		0x4000
		ds		"AB"				; ID（zma の DS は文字列定義）
		dw		entry_point			; INIT
		dw		0					; STATEMENT
		dw		0					; DEVICE
		dw		0					; TEXT
		space	0x0010 - 0x000A, 0	; RESERVED（領域確保は SPACE）
entry_point:
		ld		sp, [himem]			; まず SP を初期化する
		; ... 本体 ...
		align	16384				; 16KB にパディング
```

- INIT が呼ばれる時点で Page0=MAIN-ROM、Page1=自 ROM、Page3=RAM（ワークエリア）。Page2 は機種依存（RAM 16KB 機では RAM でない）。
- RAMAD0〜3 はこの時点では未設定のことがある。SP は RAMAD ではなく HIMEM で初期化するのが安全。
- メガROM では INIT 時、Page1 の BANK0/BANK1 とも BANK#0 が出現していて、Page2 には自スロットは出現していない。32KB 化や Page2 利用には自スロット検出が先に必要。

### 自スロット（Page1）検出の骨格

BIOS に「現在のスロットを得る」ルーチンは無いので自作する。要点：

1. `IN A,[0xA8]` で基本スロット選択レジスタを読み、Page1 のビット（bit3-2）を抽出 → 基本スロット#。
2. EXPTBL の該当エントリ bit7 が 0 ならそれで確定。
3. 拡張ありなら、その基本スロット#を一時的に Page3 へ出現させ（DI 中に OUT [0xA8]）、FFFFh を読む。**読値は反転している**ので CPL して Page1 分のビットを抽出し、bit7=1 と合わせて ENASLT 形式のスロット値にする。読んだら直ちに A8h を元に戻して EI。

Page3 でこのルーチンを実行すると暴走する（Page0〜2 のいずれかで動かす）。Page2/Page3 の RAM スロット検出も同型で、Page3 は既に自スロットが Page3 にいるため A8h の切替えなしに FFFFh を読める。完全な実装は参照元の ROM_sample003.ASM／ROM_sample004.ASM と PAC/get_page1_slot.asm にある。

### RAM かどうかの判定（反転書込みテスト）

```
		ld		a, [hl]
		cpl
		ld		[hl], a
		cp		a, [hl]			; 一致すれば RAM
		cpl
		ld		[hl], a			; 元の値に戻す（RAM だった場合の復元）
		; Zf=1 なら RAM、CPL/LD はフラグを変えないので CP の結果が残る
```

Page2 が RAM かで RAM 32KB 以上かを判別できる。Page2 と Page3 の RAM スロットが同一とは限らないので個別に検出する。

### Page0 を切り替えたい場合

ENASLT は Page0 にあるため Page0 切替には使えない。A8h と FFFFh を直接操作する自作ルーチン（RAM 上に置くか、切替えても自分を見失わない Page に置く）が必要になる。実装例は参照元の ROM_sample005.ASM（local_enaslt0）。

## ハマりどころ

- **ENASLT は割込み禁止のまま戻り、全レジスタを破壊する**。戻し忘れると割込みが止まったままになる。対策済みなら戻り次第 EI してよい。
- **自分がいる Page を切り替えると暴走**。ENASLT のコードがある Page0 の切替は ENASLT 自身では不可能。スタックのある Page3 の切替も原則禁止。
- **拡張スロット選択レジスタ（FFFFh）への無条件書込みは厳禁**。拡張されていないスロットでは FFFFh は実メモリそのもの。マッパー RAM のセグメント内容（例：フォントデータ）を 1byte 破壊する事故が起きる。書く前に必ず EXPTBL で拡張有無を確認する。
- FFFFh の読出し値は反転している。CPL し忘れると拡張スロット#を取り違える。
- **マッパーセグメント選択レジスタ（FCh〜FFh）は読み出してはいけない**（書込み専用）。現在値は GET_PH/GET_Pn（ワークエリアの記憶）で知る。
- PUT_P3 は何もしないダミー、GET_P3 は常に 0。Page3 のセグメントは切り替えられない前提で設計する。
- RD_SEG/WR_SEG は Page2 を勝手に切り替え、割込み禁止で戻る。スタックが Page2 にあると戻り先を失う。
- CAL_SEG/CALLS は内部で裏レジスタ（AF',BC',DE',HL'）を使う。裏レジスタを引数に使う呼出しには使えない。Page3 へのコールはセグメント切替なしの単なる CALL になる。
- FRE_SEG は所有者チェックが無い。他プログラムのセグメント（turboR の BIOS コピー用システムセグメント等）を誤って解放するとシステムが壊れる。確保時の戻り値（A=セグメント#、B=スロット#）を正確に記録する。
- スロット切替は重い処理。ゲームのメインループで RDSLT/CALSLT を多用せず、ENASLT で最小限に切り替えるか、マッパーのダイレクトページング（I/O 書込みのみ）で済ませる。
- メモリマップドレジスタを持つカートリッジ（SPI 付き SD カートリッジ等）は、読出し自体に副作用がある。RDSLT で無差別に読むと受信動作などが誤発する。
- ASCII-16K/8K のバンクレジスタは Page1 にしかない。Page1 に RAM を出している構成で Page2 のバンクを替えるには Page1 の一時切替えが要る。
- Konami SCC で BANK2 に BANK#63 は出せない（SCC レジスタ空間になる）。BANK#63 のデータは BANK0/1/3 経由で読む。
- ASCII16X は BIOS の拡張スロット検出書込みで起動時に BANK1 が書き換わっていることがある。BANK0 から起動し、BANK1 を使う前にバンクレジスタを明示初期化する。Flash の消去／書込みルーチンは Flash 上に置けない（RAM 上に置く）。バンク選択アドレス範囲（6000h-6FFFh 等）へのデータ書込みはバンク切替と干渉する。
- Panasonic タイプは BANK5 と BANK6 の下位レジスタアドレスが入れ替わっている。表を鵜呑みにせず対象を確認する。
- ROM INIT 時点では RAMAD0〜3 が未設定のことがある（ディスク BIOS の初期化前）。RAM スロットの決め打ちや RAMAD 参照はしない。
- Page2/Page3 の RAM スロットは別スロットのことがある。「Page3 の RAM ＝ Page2 の RAM」と決め打つプログラムは RAM 16KB 機や一部 MSX2 で壊れる（マッパー RAM 機では同一）。

## 参照元

主素材（ユーザーの msx_documents リポジトリ「MSXメモリアーキテクチャ」）:

- リポジトリ相対： `memory/MSX_memory_architecture_md/MSX_memory_architecture.md`（第2章 スロット／第3章 メモリマッパー／第4章 メガROM／第5章 ROMカートリッジ／第7章 補足）
- ローカル： `~/workspace/msx_documents_work/memory/MSX_memory_architecture_md/MSX_memory_architecture.md`
- サンプル： リポジトリ相対 `memory/samples/`（ROM/ROM_sample001〜005.ASM、MemoryMapper/MEMMAPPER.ASM・MMAP.ASM、MAPCHK/、GTDUMP/、PAC/get_page1_slot.asm、ALL_RAM_ROM/all_ram.asm）
- ローカル： `~/workspace/msx_documents_work/memory/samples/`

補助素材（MSX-Datapack Vol.1〜3 OCR 合本。マッパージャンプテーブルと ALL_SEG 規約の裏取りに使用。OCR 誤りがあるため数値の最終確認は主素材で行うこと）:

- ローカル： `~/workspace/reference/msx-datapack/MSX-Datapack_all.md`
