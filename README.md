# CSAPP × DDIA 2e 實作學習計畫

30 週、每週 8–10 小時：前 14 週 CSAPP 配 CMU 官方 Labs 打底層基本功，後 16 週 DDIA 第二版配 MIT 6.5840 與 Gossip Glomers 做分散式系統。每週都是讀一章、做一段 Lab、寫一個小東西、週末寫一篇筆記。

## 為什麼這樣排

**先 CSAPP、再 DDIA，不交錯。** CSAPP 的行程、記憶體、網路、並行是 DDIA 的地基；Proxy Lab 寫完再進分散式，6.5840 的 RPC 和並行 bug 會好懂很多。兩本同時讀，每週 8–10 小時會被切得太碎。

| 階段 | 期間 | 週數 | 主軸 |
| --- | --- | --- | --- |
| CSAPP | 2026/12/14 – 2027/03/21 | 14 | Data → Bomb → Attack → Cache → Shell → Malloc → Proxy |
| DDIA 2e | 2027/03/22 – 2027/07/11 | 16 | Gossip Glomers 暖身 → MapReduce → KV → Raft → KV Raft |

CSAPP Ch4（處理器架構）先略過，對後端面試幫助小；Ch5、Ch7 以速讀為主。6.5840 用 Go，所以第 14 週安排 Go 暖身。Raft（W24–W27）是整份計畫最難的段落，時間不夠就讓它延一兩週，不要硬趕。

## 每週節奏

1. **週一到週三 · 閱讀（約 3 小時）**：讀當週章節，做書裡的 practice problems，不要只看。
2. **週四到週五 · Lab（約 3–4 小時）**：做當週的 Lab 段落，卡住先自己 debug 30 分鐘再查資料。
3. **週六 · 小專案（約 2 小時）**：做當週的「小東西」，程式碼推上 GitHub。
4. **週日 · 筆記（約 1 小時）**：回答當週的筆記題目，用自己的話寫，講不清楚的地方就是還沒懂。

## 面試準備軌道

跟 30 週主線並行，每週多 3–4 小時（例如兩個平日晚上，或週末一個時段）。演算法從 W1 開始，系統設計從 W20 加入，行為面試從 W24 加入，W28–W30 用 45 分鐘計時 mock 收尾。每週內容寫在下方進度清單的「面試準備」。

| 項目 | 期間 | 內容 |
| --- | --- | --- |
| 演算法 | W1–W29 | [NeetCode 150](https://neetcode.io/practice/practice/neetcode150) 依主題刷（18 個主題、150 題），每週 4–7 題；Bit Manipulation 提前到 W2 配 Data Lab |
| 系統設計 | W20–W30 | 每週一題，對應當週 DDIA 章節，計時 45 分鐘出聲練 |
| 行為面試 | W24–W30 | 寫 7 個 STAR 故事：衝突、主導負責、失敗、模糊情境、影響、使用者、技術深挖，對照 [Amazon Leadership Principles](https://www.amazon.jobs/content/en/our-workplace/leadership-principles) |
| 計時 mock | W28–W30 | 45 分鐘模擬面試：演算法、系統設計、behavioral |

**節奏**

1. **平日晚上 ×2 · 演算法（約 2–2.5 小時）**：每題先自己想 20–25 分鐘，想不出來再看 NeetCode 解說影片；隔幾天不看答案重寫一次。
2. **週末 · 系統設計（W20 起，約 1 小時）**：計時 45 分鐘、出聲講：需求與規模估算 → API → 資料模型 → 高階架構 → 深挖瓶頸與取捨，講完對照當週 DDIA 章節補洞。
3. **週末 · 行為面試（W24 起，約 30 分鐘）**：用 STAR（Situation、Task、Action、Result）寫 1–2 個故事，標出對應的 Leadership Principles，Result 盡量有數字。

題數依 neetcode.io 上 NeetCode 150 的主題分組（2026/10/30 查）。忙的週先保 Lab，面試題可以順延。

## 每週技術精讀

每週一推一份技術精讀（新的在上面），在 [進度頁](https://penguin-yeh.github.io/csapp-ddia-study/) 會放進對應那一週的卡片裡（📰 本週精讀）。

### 2026/12/21 · W1 位元與整數 · 工程部落格 · 約 15 分鐘

**[How and why the leap second affected Cloudflare DNS](https://blog.cloudflare.com/how-and-why-the-leap-second-affected-cloudflare-dns/)**（John Graham-Cumming，Cloudflare Blog，2017/01/01）

- **為什麼值得讀**：2017 年元旦有閏秒，Cloudflare 用 Go 寫的 DNS 服務 RRDNS 因為 `rtt := time.Now().Sub(start)` 遇到時鐘倒退，量出負的延遲。平滑後平均值也跟著變負，最後丟進 `rand.Int63n()`，它收到負數就 panic，高峰時約 0.2% 的 DNS 查詢受影響。這篇同時講到有號整數和分散式系統的時間陷阱，也是一份寫得很好的事故檢討。
- **閱讀重點**
  1. wall clock（NTP、閏秒會調整）和 monotonic clock（只會往前）的差別，以及 Go 當時還沒有 monotonic 時間來源
  2. 為什麼一個負樣本一開始沒事，累積幾次平滑後才出事；把沒檢查過的有號數交給只收正數的 API
  3. 時間軸（00:00 到 06:45）：先修一台 canary、再修一個 canary 機房，然後優先修錯誤最多的機房。修法是丟掉目前的效能資料，等時間往前走再重新正規化
- **讀完動手**：用 C 寫 `rtt_demo.c`，分別用 `CLOCK_REALTIME` 和 `CLOCK_MONOTONIC` 量 `usleep(10000)`。再寫 `smooth()` 和一個仿 `rand.Int63n`、n ≤ 0 就 `abort()` 的 `pick()`，餵一個倒退 1 秒的假樣本，看平均值第幾次變負。接著改用 MONOTONIC，並把負的時間差丟掉，確認不再 abort。加分：用 `-fsanitize=undefined` 檢查 `avg * 7` 會不會溢位。
- **選讀**：[Proposal: Monotonic Elapsed Time Measurements in Go](https://github.com/golang/proposal/blob/master/design/12914-monotonic.md)（Russ Cox），約 20 分鐘。這份提案提到這次事故，做法是讓 `time.Time` 同時帶 wall 和 monotonic 兩個讀數。可以對照 Java 的 `currentTimeMillis()` 和 `nanoTime()`。

### 2026/12/14 · W1 位元與整數 · 論文 · 約 60 分鐘

**[Better bitmap performance with Roaring bitmaps](https://arxiv.org/abs/1402.6407)**（S. Chambi, D. Lemire, O. Kaser, R. Godin（arXiv:1402.6407，2016 年版））

- **為什麼值得讀**：bitmap 就是把整數集合變成一排位元，交集、聯集直接用 AND、OR 一次處理 64 個元素，資料庫和搜尋引擎的索引都靠它。問題是資料稀疏時很浪費記憶體。Roaring 的解法很簡單：把 32-bit 整數拆成「高 16 位元當 key、低 16 位元放進 container」，每個 container 依元素多寡選用排序陣列或 2^16-bit 的 bitmap，分界點就是 4096。論文說它比 WAH、Concise 這類 RLE 壓縮常常小 2 倍、交集最多快 900 倍，Java 版已被 Apache Spark、Druid 採用，Lucene 5.0 也用了類似格式。整篇的演算法全是 W1 的位元技巧：popcount、x & -x、x & (x-1)，讀起來不會卡在數學。
- **閱讀重點**
  1. 第 2 節的資料結構：為什麼門檻剛好是 4096？自己算一下：一個 bitmap container 固定 2^16 bits = 8 KB，一個陣列 container 每個元素 16 bits，元素超過幾個時陣列就比 bitmap 大？再想想 §3 說查詢 x 時先用 x / 2^16 找 container、再用 x mod 2^16 找位置，換成 shift 和 mask 要怎麼寫
  2. Algorithm 1 與 Algorithm 3：兩個 bitmap container 做 OR／AND 就是跑 1024 個 64-bit word，邊做邊用 bitCount 累加基數；交集的結果若 ≤ 4096 就直接轉成陣列。這裡可以對照你在 Data Lab 寫的 bitCount
  3. Algorithm 2（把 bitmap 轉成整數清單）：t = w AND −w 取出最低的 1，bitCount(t − 1) 算出它的位置，w = w AND (w − 1) 把它清掉。用 w = 0b101100 手算一遍，並想想為什麼論文特別註明「assume two's-complement arithmetic」。最後看 §4 陣列交集何時用 merge、何時用 galloping（基數差超過 64 倍）
- **讀完動手**：用 C 寫一個迷你 Roaring（只支援 32-bit、array 與 bitmap 兩種 container）：`rb_add(rb *r, uint32_t x)`、`bool rb_contains(const rb *r, uint32_t x)`、`rb *rb_and(const rb *a, const rb *b)`、`uint64_t rb_cardinality(const rb *r)`。key 用 `x >> 16`、低位用 `x & 0xFFFF`，陣列超過 4096 個元素時轉成 bitmap（用 `bits[i >> 6] |= 1ULL << (i & 63)`），bitmap 轉回陣列時用 Algorithm 2 的 `w & -w` 技巧。驗收：隨機產生 10^6 個 uint32 放進兩個集合，跟用排序陣列＋雙指標算出的交集逐一比對完全相同；分別插入「0..9999 連續值」和「隨機稀疏值」，印出每種 container 各有幾個、總共用了多少 bytes，對照同樣元素存成 uint32 陣列要多少。加分：用 `__builtin_popcountll` 和你自己 Data Lab 版的 bitCount 各跑一次 bitmap AND，比較速度。
- **選讀**：[Roaring Format Specification（RoaringBitmap/RoaringFormatSpec）](https://github.com/RoaringBitmap/RoaringFormatSpec)，約 20 分鐘，讀 General layout 和 1–4 小節加 Worked example 就好。這是多種語言實作共用的序列化格式：所有 word 都是 little endian；cookie header 的低 16 位元若是 SERIAL_COOKIE（12347），高 16 位元存的是 container 數量減 1，後面再接一串 bitset 標記哪些是 run container；每個 container 再用 16 bits key ＋ 16 bits（基數−1）描述。又是一份「整數怎麼放進位元組」的實例，正好接上週 LevelDB 的 varint。

### 2026/12/07 · W1 位元與整數 · 原始碼 · 約 45 分鐘

**[LevelDB 原始碼：util/coding.h／coding.cc（Fixed 與 Varint 整數編碼）](https://github.com/google/leveldb/blob/1.23/util/coding.cc)**（LevelDB 1.23，google/leveldb；標頭檔 [util/coding.h](https://github.com/google/leveldb/blob/1.23/util/coding.h)）

- **為什麼值得讀**：LevelDB 把每個 key、value 長度、SSTable 的區塊位址存進磁碟前，都要先把整數變成位元組，這兩個檔案就是它的做法：固定長度用 little-endian，長度和位移用 varint（每個位元組 7 bits 資料加 1 bit「後面還有」）。整份不到 300 行，全是 CSAPP 2.1 的位元組順序加 Data Lab 的 shift 和 mask，也是之後 DDIA 第 4 章講編碼、第 3 章講 SSTable 時會一直遇到的基本功。
- **閱讀重點**
  1. coding.h 開頭註解（L5–8）和 `EncodeFixed32`／`DecodeFixed32`（L54–89）：為什麼一個一個位元組 shift 出來，而不是直接 `memcpy` 整個 uint32？註解說「Recent clang and gcc optimize this to a single mov」，想想這樣寫在 big-endian 機器上會發生什麼事（答案：結果一樣，這就是 endian-neutral）
  2. `EncodeVarint32`（coding.cc L21–47）展開成 5 個 if，`EncodeVarint64`（L55–64）卻用 while 迴圈：`v | B` 把最高位設成 1 當延續旗標，存進 uint8_t 時高位自動被截掉。算算看 300 會編成哪兩個位元組？2^32−1 要幾個位元組？
  3. 解碼端 `GetVarint32Ptr`（coding.h L108–118）先處理「只有 1 個位元組」的快速路徑，再交給 `GetVarint32PtrFallback`（coding.cc L86–102）；注意 `shift <= 28` 和 `p < limit` 兩個條件各自擋掉哪種壞資料，以及失敗時為什麼回傳 nullptr 而不是亂讀
- **讀完動手**：用 C 寫 `varint.c`：實作 `size_t put_varint64(uint8_t *dst, uint64_t v)`、`const uint8_t *get_varint64(const uint8_t *p, const uint8_t *limit, uint64_t *v)`，再加上選讀裡 protobuf 的 ZigZag：`zz_encode(int64_t n)` 與 `zz_decode(uint64_t z)`。驗收：隨機 10^6 個 uint64 和 int64（含 0、−1、INT64_MIN、INT64_MAX）encode→decode 都要完全還原；印出 −1 直接當 varint 和先 ZigZag 再 varint 各佔幾個位元組；輸入被截斷（少最後一個位元組）或超過 10 個位元組時要回傳 NULL。加分：用 `-fsanitize=undefined` 編譯，確認你的 `zz_encode` 沒有對有號數左移造成 UB。
- **選讀**：[Protocol Buffers 文件：Encoding（Base 128 Varints 與 ZigZag）](https://protobuf.dev/programming-guides/encoding/)，約 15 分鐘，讀 Base 128 Varints 和 Signed Integers 兩節就好。重點是 int32 的負數會被當成 64-bit 補數編成 10 個位元組，所以 sint32 改用 ZigZag：`(n << 1) ^ (n >> 31)`，0、−1、1、−2 依序變成 0、1、2、3。跟 LevelDB 的 varint 是同一套格式。

### 2026/11/30 · W1 位元與整數 · 工程部落格 · 約 20 分鐘

**[Sharding & IDs at Instagram](https://medium.com/instagram-engineering/sharding-ids-at-instagram-1cf5a71e5a5c)**（Instagram Engineering（Medium，2012/12/30））

- **為什麼值得讀**：分散式系統第一個會撞到的問題：資料分到很多台資料庫之後，auto-increment 主鍵就不能用了，ID 要怎麼發？Instagram 比較了 UUID、Twitter Snowflake、Flickr ticket server 三種做法，最後在 PostgreSQL 裡用 41 + 13 + 10 bits 拼出一個 64-bit、可依時間排序的 ID。整篇的核心就是 shift 和 OR，跟你 W1 的 Data Lab 完全同一套功夫，也是系統設計面試「設計一個 unique ID generator」的標準答案之一。
- **閱讀重點**
  1. Existing solutions 的三種做法（應用程式自己產 UUID／ObjectId、Snowflake 專用服務、DB ticket server）各自的優缺點，以及他們為什麼嫌 Snowflake「moving parts」太多
  2. Our solution：41 bits 毫秒時間（自訂 epoch）＋ 13 bits 邏輯 shard ID ＋ 10 bits 序號（mod 1024），對照文中 `id = ms << (64-41)`、`id |= shard << (64-41-13)`、`id |= seq % 1024` 三步，自己算每個欄位的上限：41 bits 能撐幾年？每個 shard 每毫秒最多幾個 ID？
  3. 「幾千個邏輯 shard 對應到少量實體 DB，每個邏輯 shard 是一個 Postgres schema」：為什麼這樣之後搬資料不用重新分桶（re-bucket）？想想 ID 用的是有號 bigint，最高位元為什麼最好留 0
- **讀完動手**：用 C 寫 `uint64_t make_id(uint64_t ms, uint32_t shard, uint32_t seq)` 和反向的 `decode_id`，依 Instagram 的 41/13/10 版面編碼、用 shift 與 mask 解碼。測試：隨機 10^6 組合 encode→decode 要完全還原；同一 shard 內時間遞增時 ID 一定遞增；shard 傳入 ≥ 8192 時要回報錯誤而不是默默蓋到別的欄位。加分：照選讀 Discord 的 42/5/5/12 版面再寫一組，比較兩者每毫秒能發幾個 ID。
- **選讀**：[Discord API Reference：Snowflakes](https://discord.com/developers/docs/reference#snowflakes)，約 10 分鐘。Discord 用 Twitter 的 snowflake 格式：42 bits 時間戳（epoch 是 2015 年第一秒）＋ 5 bits worker ＋ 5 bits process ＋ 12 bits 序號，表格裡直接寫了 `(snowflake >> 22) + 1420070400000` 這類解碼式。也注意它說 ID 在 HTTP API 一律回傳字串，以免某些語言整數溢位（想想 JavaScript 的 number）。

### 2026/11/23 · W1 位元與整數 · 論文 · 約 60 分鐘

**[HyperLogLog: the analysis of a near-optimal cardinality estimation algorithm](https://algo.inria.fr/flajolet/Publications/FlFuGaMe07.pdf)**（Philippe Flajolet, Éric Fusy, Olivier Gandouet, Frédéric Meunier（AofA 2007））

- **為什麼值得讀**：論文摘要說：只用 1.5 KB 記憶體，就能估出超過 10^9 個不重複元素，誤差約 2%。核心技巧其實很「Data Lab」：把元素 hash 成一串位元，前幾個位元決定放哪個暫存器，剩下的位元數「最左邊的 1 在第幾位」。Redis 的 PFADD／PFCOUNT 就是它的實作，系統設計面試問「每天有多少不重複使用者」時，這也是最常見的解法。你還在 W1，剛好用位元的角度讀它。
- **閱讀重點**
  1. Fig. 2：m = 2^b 個暫存器，hash 值的前 b 個位元當暫存器編號，剩下的位元 w 算 ρ(w)（最左邊 1 的位置），每個暫存器只留最大值。想想看：為什麼「看過開頭連續 k 個 0」大約代表見過 2^k 個不同元素？
  2. 合併估計：用調和平均 E = α_m · m² · (Σ 2^(−M[j]))^(−1)，標準誤差約 1.04/√m。自己算算 m = 2048 時誤差多少，以及為什麼每個暫存器只要 5 bits 左右就夠（摘要表格寫 ≤5 bits）
  3. §4 Discussion 的 Figure 3：暫存器改成從 0 開始、估計值 ≤ 5m/2 時改用 linear counting 的 small range correction，以及 32-bit hash 接近 2^32 時的 large range correction。這些是把數學變成能上線的程式時補上的洞
- **讀完動手**：用 C 寫一個迷你 HLL：`uint8_t reg[1 << 14]`，`hll_add(uint64_t h)` 用低 14 位元當暫存器索引，右移 14 位後用 `__builtin_ctzll(h) + 1`（或你 popcount 小專案裡的位元技巧）算 ρ，記得先把最高位補 1 避免全 0。用 splitmix64 把 0..10^6−1 打散後餵進去，印出估計值和相對誤差，看有沒有落在 1.04/√16384 ≈ 0.81% 附近。加分：把暫存器壓成 6-bit 緊密排列，對照下面選讀 Redis 的 `HLL_DENSE_GET_REGISTER`。
- **選讀**：[Redis 原始碼：src/hyperloglog.c（Redis 7.2.5）](https://github.com/redis/redis/blob/7.2.5/src/hyperloglog.c)，約 30 分鐘。先讀檔案開頭講 dense／sparse 表示法的長註解，再看 `hllPatLen`（L452）怎麼用 MurmurHash64A 加上數尾端 0 算出 ρ，最後看 `HLL_DENSE_GET_REGISTER`（L339）怎麼把 6-bit 暫存器跨位元組取出來，全都是 Data Lab 的 shift 和 mask。

### 2026/11/02 · W1 位元與整數 · 原始碼 · 約 60 分鐘

**[Redis 原始碼：src/bitops.c（BITCOUNT／BITFIELD 的位元運算）](https://github.com/redis/redis/blob/7.2.5/src/bitops.c)**（Redis 7.2.5）

- **為什麼值得讀**：Redis 的 BITCOUNT 用的就是你這週小專案要寫的 SWAR popcount，BITFIELD 則把補數、sign extension、溢位偵測全部用 C 做了一遍，是 CSAPP 2.1–2.3 在真實後端系統裡的樣子。
- **閱讀重點**
  1. `redisPopcount`（L40–99）：查表處理未對齊的開頭，再一次 7 個 uint32 做 SWAR（0x55555555 → 0x33333333 → 0x0F0F0F0F，最後乘 0x01010101 右移 24），想想為什麼乘法能把四個位元組加總
  2. `getUnsignedBitfield` → `getSignedBitfield`（L229–259）：任意寬度的有號欄位怎麼靠最高位元做 sign extension，註解裡怎麼談 unsigned 轉 signed 的 undefined behavior
  3. `checkSignedBitfieldOverflow`（L325–380）：先用 unsigned 相加避免 UB，再分 WRAP／SAT／FAIL 三種溢位處理，對照 Data Lab 的 isTmax 和溢位判斷
- **讀完動手**：把 `redisPopcount` 的 SWAR 寫法搬進你的 popcount 小專案當第四種實作 `popcount_redis`，跟 `__builtin_popcount` 對 10^6 個隨機數比對結果，並在 `make bench` 加上它的 ns/op。
- **選讀**：[Redis 指令文件：BITFIELD](https://redis.io/docs/latest/commands/bitfield/)，約 10 分鐘，先看 OVERFLOW WRAP／SAT／FAIL 的範例，再回頭讀 `checkSignedBitfieldOverflow` 會更好懂。

### 2026/10/30 · W1 暖身 · 工程部落格 · 約 15 分鐘

**[Extra, Extra - Read All About It: Nearly All Binary Searches and Mergesorts are Broken](https://research.google/blog/extra-extra-read-all-about-it-nearly-all-binary-searches-and-mergesorts-are-broken/)**（Joshua Bloch，Google Research Blog，2006）

- **為什麼值得讀**：Java Arrays 二分搜尋的整數溢位 bug 藏了約 9 年；陣列約 2^30 元素時 low + high 溢位成負數，正是 CSAPP 2.3 的補數溢位。
- **閱讀重點**
  1. 用補數加法溢位解釋 `(low + high) / 2` 為什麼壞掉
  2. `low + (high - low) / 2`、`>>> 1`、轉 unsigned 三種修法各自為什麼可行
  3. 2008 更新：C 的有號溢位是 undefined behavior，為什麼 Java 的修法搬到 C/C++ 不保證成立
- **讀完動手**：寫一個 C 程式：`int low = 1 << 30, high = (1 << 30) + 10;` 印出 `(low + high) / 2` 和 `low + (high - low) / 2`，再用 `-fsanitize=undefined` 編譯，看會不會抓到溢位。
- **選讀**：[Go 原始碼：math/bits/bits.go](https://github.com/golang/go/blob/master/src/math/bits/bits.go)，約 30 分鐘，依序看 `Add64` → `OnesCount64` → `LeadingZeros64`，跟 Data Lab 的思路很像。

## 進度

### 第一階段：CSAPP + CMU Labs（2026/12/14–2027/03/21）

> CS:APP 第 3 版，Labs 用官網的 Self-Study Handout

- [ ] **W1 · 12/14 週 · 位元與整數**
  - 累的時候只做這個：讀 §2.2.3 Two's-Complement Encodings，做這一小節的第一題 Practice Problem（4 位元的無號與補數換算），對完章末解答就算完成
  - 閱讀：CSAPP Ch1 系統漫遊；Ch2.1–2.3 資訊表示、整數
  - Lab：Data Lab：整數題（bitXor、isTmax、conditional 等）
  - 小專案：寫一個 `popcount` / `bitcount` 小工具，配單元測試涵蓋邊界值
  - 影片：CMU 15-213 F15 Lecture 01、Lecture 02、Lecture 03、Recitation 3（官方 Panopto，連結見 [specs/W01.md](specs/W01.md)）
  - 推薦：［論文］The UNIX Time-Sharing System（1974）；［部落格］The LMAX Architecture（2011）
  - 完整規格（目標、影片、閱讀小節、Lab 指令、小專案 spec）：[specs/W01.md](specs/W01.md)
  - 筆記題目：用自己的話解釋：為什麼補數讓加減法共用同一套電路？哪些情況會溢位？
  - 面試準備：演算法：NeetCode 150 Arrays & Hashing 前 5 題
- [ ] **W2 · 12/21 週 · 浮點數**
  - 累的時候只做這個：讀 §2.4.2 IEEE Floating-Point Representation，手算 `1.0f` 的 sign、exponent、fraction 三段位元，用 Python `struct.pack('>f', 1.0).hex()` 對上答案就算完成
  - 閱讀：Ch2.4 浮點數
  - Lab：Data Lab：浮點題（floatScale2、floatFloat2Int 等），完成整個 Lab
  - 小專案：CLI：輸入一個 float，印出 sign / exponent / fraction 與實際值
  - 筆記題目：為什麼 0.1 + 0.2 ≠ 0.3？denormalized 數存在的意義是什麼？
  - 面試準備：演算法：NeetCode 150 Bit Manipulation 全部 7 題（提前做，配 Data Lab）
- [ ] **W3 · 12/28 週 · 機器碼：控制流程**
  - 閱讀：Ch3.1–3.6 組合語言基礎、算術、條件與迴圈
  - Lab：Bomb Lab：phase 1–3（學會 `gdb` 和 `objdump -d`）
  - 小專案：同一段 C 用 `-O0` 和 `-O2` 編譯，對照組合語言差異
  - 筆記題目：畫出 if / switch / loop 對應的組語樣板，`switch` 什麼時候會變成跳轉表？
  - 面試準備：演算法：Arrays & Hashing 後 4 題
- [ ] **W4 · 01/04 週 · 機器碼：程序與資料**
  - 閱讀：Ch3.7–3.9 程序呼叫、陣列、結構
  - Lab：Bomb Lab：phase 4–6（含 secret phase 可選）
  - 小專案：手畫一次遞迴函式的 stack frame，再用 `gdb` 單步驗證
  - 筆記題目：callee-saved 與 caller-saved 暫存器的分工，以及為什麼要這樣分
  - 面試準備：演算法：Two Pointers 全部 5 題
- [ ] **W5 · 01/11 週 · 緩衝區溢位**
  - 閱讀：Ch3.10 指標、緩衝區溢位與防護
  - Lab：Attack Lab：code injection 3 題 + ROP 2 題
  - 小專案：寫一個有漏洞的小程式，開關 `-fstack-protector`、ASLR 觀察差異
  - 筆記題目：canary、ASLR、NX 各擋住哪種攻擊？ROP 為什麼能繞過 NX？
  - 面試準備：演算法：Sliding Window 全部 6 題
- [ ] **W6 · 01/18 週 · 記憶體階層**
  - 閱讀：Ch6 記憶體階層（Ch4 處理器架構可略過或之後補）
  - Lab：Cache Lab Part A：寫一個 cache 模擬器
  - 小專案：benchmark：二維陣列按列走 vs 按行走，量出時間差
  - 筆記題目：解釋 locality，並用你的 benchmark 數字當證據
  - 面試準備：演算法：Stack 全部 6 題
- [ ] **W7 · 01/25 週 · 效能最佳化**
  - 閱讀：Ch5 速讀（5.1–5.9），重點放在 loop unrolling 與 memory aliasing
  - Lab：Cache Lab Part B：最佳化矩陣轉置的 miss 數
  - 小專案：用 `perf stat` 量自己的轉置版本 cache miss
  - 筆記題目：blocking 為什麼能降低 miss？跟資料庫的 page 有什麼共通點？
  - 面試準備：演算法：Binary Search 全部 7 題
- [ ] **W8 · 02/01 週 · 連結與行程**
  - 閱讀：Ch7 連結（速讀）；Ch8.1–8.4 例外控制流、行程
  - Lab：Shell Lab：先完成 `eval`、內建指令、fork/exec
  - 小專案：小程式：fork 出 N 個子行程，父行程用 `waitpid` 回收並印 exit status
  - 筆記題目：static vs dynamic linking 的取捨；zombie 和 orphan 行程是怎麼產生的
  - 面試準備：演算法：Linked List 前 6 題
- [ ] **W9 · 02/08 週 · 訊號**
  - 閱讀：Ch8.5–8.8 訊號、非區域跳轉
  - Lab：Shell Lab：完成 job control（ctrl-c、ctrl-z、fg、bg、jobs）
  - 小專案：故意寫出 signal handler 的 race，再用 `sigprocmask` 修好
  - 筆記題目：為什麼 handler 裡只能呼叫 async-signal-safe 函式？
  - 面試準備：演算法：Linked List 後 5 題
- [ ] **W10 · 02/15 週 · 虛擬記憶體**
  - 閱讀：Ch9.1–9.8 位址翻譯、TLB、`mmap`
  - Lab：Malloc Lab：先做 implicit free list 版本，能過正確性測試
  - 小專案：用 `mmap` 讀大檔 vs `read()`，比較速度與 page fault 次數
  - 筆記題目：一次 load 指令從虛擬位址到拿到資料，經過了哪些步驟？
  - 面試準備：演算法：Trees 第 1–5 題
- [ ] **W11 · 02/22 週 · 動態記憶體配置**
  - 閱讀：Ch9.9–9.11 動態配置、GC 概念、常見記憶體 bug
  - Lab：Malloc Lab：改成 explicit 或 segregated free list，拉高 util 與 throughput
  - 小專案：把 allocator 的 util / throughput 做成表格，記錄每次改動的效果
  - 筆記題目：first-fit、best-fit、segregated fit 的取捨，跟 jemalloc / tcmalloc 的設計對照
  - 面試準備：演算法：Trees 第 6–10 題
- [ ] **W12 · 03/01 週 · I/O 與網路**
  - 閱讀：Ch10 系統層級 I/O；Ch11 網路程式設計
  - Lab：Proxy Lab Part I：循序版 HTTP proxy
  - 小專案：照書做 Tiny Web Server，用 `curl` 和瀏覽器測
  - 筆記題目：socket → bind → listen → accept 的流程；RIO 套件解決了什麼問題？
  - 面試準備：演算法：Trees 第 11–15 題
- [ ] **W13 · 03/08 週 · 並行程式設計**
  - 閱讀：Ch12 並行：行程、I/O 多工、執行緒、同步
  - Lab：Proxy Lab Part II + III：多執行緒 + LRU 快取
  - 小專案：把 proxy 改成 thread pool，壓測比較 thread-per-request
  - 筆記題目：thread-per-request、thread pool、event loop（epoll）各適合什麼場景？
  - 面試準備：演算法：Tries 全部 3 題 + Heap / Priority Queue 前 2 題
- [ ] **W14 · 03/15 週 · 緩衝週 + Go 暖身**
  - 閱讀：回顧 CSAPP 筆記，寫一篇總結；開始 A Tour of Go
  - Lab：補完前面沒做完的 Lab
  - 小專案：用 Go 重寫 Tiny Web Server 的核心，為 6.5840 熱身
  - 筆記題目：CSAPP 總結：哪三個觀念最改變你寫程式的方式？（春節前後，進度可放慢）
  - 面試準備：演算法：Heap / Priority Queue 後 5 題；回頭重寫前面卡住的題目

### 第二階段：DDIA 2e + 6.5840（2027/03/22–2027/07/11）

> 章名依 O'Reilly 第二版目錄（2026 年出版，共 14 章）；6.5840 Lab 編號依 Spring 2026 課表

- [ ] **W15 · 03/22 週 · 架構取捨與非功能需求**
  - 閱讀：DDIA 2e Ch1 Trade-Offs in Data Systems Architecture；Ch2 Defining Nonfunctional Requirements
  - Lab：Gossip Glomers #1 Echo、#2 Unique ID Generation（熟悉 Maelstrom）
  - 小專案：替自己公司的一個服務寫出 p50 / p99 延遲與負載描述
  - 筆記題目：為什麼看 p99 而不是平均？用 Ch2 的社群時間軸案例練一次 fan-out 取捨
  - 面試準備：演算法：Backtracking 前 5 題
- [ ] **W16 · 03/29 週 · 資料模型**
  - 閱讀：Ch3 Data Models and Query Languages
  - Lab：6.5840 Lab 1 MapReduce：先讀 MapReduce 論文，寫 worker
  - 小專案：同一份資料分別用關聯式、文件式、圖模型建模，比較查詢寫法
  - 筆記題目：什麼情況選 document model？event sourcing / CQRS 解決了什麼？
  - 面試準備：演算法：Backtracking 後 5 題
- [ ] **W17 · 04/05 週 · 儲存引擎（上）**
  - 閱讀：Ch4 Storage and Retrieval：Log-Structured Storage、B-Trees、兩者比較
  - Lab：6.5840 Lab 1：完成 coordinator、容錯（worker 掛掉重派）
  - 小專案：迷你 LSM-tree KV：WAL + memtable + SSTable 落盤
  - 筆記題目：LSM-tree vs B-tree 的寫放大、讀放大、空間放大
  - 面試準備：演算法：Graphs 第 1–5 題
- [ ] **W18 · 04/12 週 · 儲存引擎（下）**
  - 閱讀：Ch4 後半：分析型儲存、列式儲存、全文與向量索引
  - Lab：Gossip Glomers #3 Broadcast（3a–3c）
  - 小專案：幫 LSM-tree 加 compaction 和 Bloom filter，量讀取效能變化
  - 筆記題目：OLTP 與 OLAP 的儲存為什麼長得不一樣？
  - 面試準備：演算法：Graphs 第 6–9 題
- [ ] **W19 · 04/19 週 · 編碼與演進**
  - 閱讀：Ch5 Encoding and Evolution
  - Lab：6.5840 Lab 2 Key/Value server（線性一致的單機 KV、處理掉包）
  - 小專案：同一份資料用 JSON 與 Protobuf 編碼，比大小與速度；試一次 schema 演進
  - 筆記題目：向前相容 vs 向後相容；durable execution 是什麼？
  - 面試準備：演算法：Graphs 第 10–13 題
- [ ] **W20 · 04/26 週 · 複製**
  - 閱讀：Ch6 Replication
  - Lab：Gossip Glomers #3 Broadcast（3d–3e，效率與網路分割）
  - 小專案：幫迷你 KV 加上 leader-follower 非同步複製
  - 筆記題目：replication lag 會造成哪些異常？read-your-writes 怎麼做？
  - 面試準備：演算法：Advanced Graphs 全部 6 題｜系統設計：分散式 Key-Value Store（複製、quorum 讀寫），45 分鐘出聲練
- [ ] **W21 · 05/03 週 · 分片**
  - 閱讀：Ch7 Sharding
  - Lab：Gossip Glomers #4 Grow-Only Counter、#5 Kafka-Style Log
  - 小專案：實作 consistent hashing ring，模擬加減節點時的資料搬移量
  - 筆記題目：key range vs hash 分片；hot spot 怎麼緩解？
  - 面試準備：演算法：1-D DP 前 6 題｜系統設計：短網址服務（ID 生成、依 key 分片、熱點）
- [ ] **W22 · 05/10 週 · 交易（上）**
  - 閱讀：Ch8 Transactions：ACID、弱隔離等級、snapshot isolation
  - Lab：Gossip Glomers #6 Totally-Available Transactions
  - 小專案：在迷你 KV 上實作 MVCC 版 snapshot isolation
  - 筆記題目：write skew 的例子，以及哪種隔離等級能防住它
  - 面試準備：演算法：1-D DP 後 6 題｜系統設計：秒殺 / 訂票下單（防超賣、隔離等級）
- [ ] **W23 · 05/17 週 · 交易（下）**
  - 閱讀：Ch8 後半：serializability（serial execution、2PL、SSI）、分散式交易
  - Lab：讀 Raft 論文（extended version）前半，準備 Lab 3
  - 小專案：寫一個 2PC 模擬器，故意讓 coordinator 在不同時間點掛掉
  - 筆記題目：2PC 為什麼會卡住？跟 consensus 差在哪？
  - 面試準備：演算法：2-D DP 前 6 題｜系統設計：支付系統（冪等、2PC vs saga）
- [ ] **W24 · 05/24 週 · 分散式系統的麻煩**
  - 閱讀：Ch9 The Trouble with Distributed Systems
  - Lab：6.5840 Lab 3A Raft leader election
  - 小專案：（本週以 Lab 為主）
  - 筆記題目：unreliable network、unreliable clock、process pause 各舉一個真實事故
  - 面試準備：演算法：2-D DP 後 5 題｜系統設計：分散式限流器 Rate Limiter（計數同步、時鐘誤差）｜行為面試：學 STAR 架構，寫故事 1「衝突」（Have Backbone; Disagree and Commit / Earn Trust）
- [ ] **W25 · 05/31 週 · 一致性與共識（上）**
  - 閱讀：Ch10 Consistency and Consensus：線性一致性、ID 生成與邏輯時鐘
  - Lab：6.5840 Lab 3B Raft log replication
  - 小專案：（本週以 Lab 為主）
  - 筆記題目：linearizability vs serializability；Lamport clock 能保證什麼、不能保證什麼
  - 面試準備：演算法：Greedy 前 4 題｜系統設計：分散式 ID 生成器 + 分散式鎖（fencing token）｜行為面試：故事 2「主導負責」（Ownership）
- [ ] **W26 · 06/07 週 · 一致性與共識（下）**
  - 閱讀：Ch10 共識一節
  - Lab：6.5840 Lab 3C persistence
  - 小專案：（本週以 Lab 為主）
  - 筆記題目：用 Raft 的角度解釋 FLP、quorum 和 fencing token
  - 面試準備：演算法：Greedy 後 4 題｜系統設計：設定中心 / 服務發現（etcd、ZooKeeper 類）｜行為面試：故事 3「失敗與學到什麼」（Learn and Be Curious / Earn Trust）
- [ ] **W27 · 06/14 週 · Raft 收尾**
  - 閱讀：回顧 Ch9–10 筆記（本週不讀新章）
  - Lab：6.5840 Lab 3D log compaction / snapshot
  - 小專案：把 Raft 的 debug log 做成可視化（依 term、server 上色）
  - 筆記題目：Raft 實作踩過的三個坑，以及怎麼抓到的
  - 面試準備：演算法：Intervals 全部 6 題｜系統設計：聊天系統（訊息順序、離線送達、在線狀態）｜行為面試：故事 4「模糊情境下做決定」（Bias for Action / Are Right, A Lot）
- [ ] **W28 · 06/21 週 · 批次處理**
  - 閱讀：Ch11 Batch Processing
  - Lab：6.5840 Lab 4A KV Raft：在 Raft 上做 KV 服務
  - 小專案：對照自己 Lab 1 的 MapReduce，列出跟 Spark 的差異
  - 筆記題目：為什麼 MapReduce 讓位給 dataflow 引擎？
  - 面試準備：演算法：Math & Geometry 前 4 題 + 1 場 45 分鐘計時 mock（演算法）｜系統設計：網頁爬蟲 + 批次建索引｜行為面試：故事 5「做出影響」（Deliver Results）、故事 6「為使用者著想」（Customer Obsession）
- [ ] **W29 · 06/28 週 · 串流處理**
  - 閱讀：Ch12 Stream Processing
  - Lab：6.5840 Lab 4B+C：snapshot 與重複請求處理
  - 小專案：用 Go 寫一個小型 stream processor：讀 log、做 tumbling window 計數
  - 筆記題目：exactly-once 實際上是怎麼做到的？
  - 面試準備：演算法：Math & Geometry 後 4 題 + 1 場 45 分鐘計時 mock｜系統設計：分散式訊息佇列（Kafka 類），45 分鐘計時 mock｜行為面試：故事 7「深挖技術問題」（Dive Deep），整理故事 × Leadership Principles 對照表
- [ ] **W30 · 07/05 週 · 收尾與總結**
  - 閱讀：Ch13 A Philosophy of Streaming Systems；Ch14 Doing the Right Thing
  - Lab：可選：6.5840 Lab 5 Sharded KV
  - 小專案：把 LSM KV、Raft、proxy 整理成 GitHub 作品集，各寫 README
  - 筆記題目：全書總結 + 拿一題系統設計題（例如設計 Twitter timeline）用學到的東西完整回答一次
  - 面試準備：總複習：2 場 45 分鐘計時 mock（演算法 + 系統設計「News Feed / Twitter timeline」），重寫錯題清單｜行為面試：每個故事練到 2 分鐘內講完，做一次完整 behavioral mock

## 資源連結

- [CS:APP3e 官方 Lab Assignments（Self-Study Handouts）](https://csapp.cs.cmu.edu/3e/labs.html)
- [CMU 15-213 課程網站](https://www.cs.cmu.edu/~213/)
- [MIT 6.5840 Distributed Systems](https://pdos.csail.mit.edu/6.824/)
- [6.5840 課表（論文與 Lab 順序）](https://pdos.csail.mit.edu/6.824/schedule.html)
- [Gossip Glomers 分散式系統挑戰](https://fly.io/dist-sys/)
- [Maelstrom（Gossip Glomers 用的測試工具）](https://github.com/jepsen-io/maelstrom)
- [DDIA 第二版介紹](https://martin.kleppmann.com/2026/03/24/designing-data-intensive-applications-2e.html)
- [DDIA 官方網站](https://dataintensive.net/)
- [NeetCode 150 題單](https://neetcode.io/practice/practice/neetcode150)
- [NeetCode 練習首頁](https://neetcode.io/practice)
- [Amazon Leadership Principles](https://www.amazon.jobs/content/en/our-workplace/leadership-principles)
- [CMU 15-213 Fall 2015 錄影（官方 Panopto）](https://scs.hosted.panopto.com/Panopto/Pages/Sessions/List.aspx#folderID=%22b96d90ae-9871-4fae-91e2-b1627b43e25e%22)
- [CMU 15-213 Fall 2015 課表（對應 CSAPP 章節）](https://www.cs.cmu.edu/afs/cs/academic/class/15213-f15/www/schedule.html)
- [CMU CSAPP 15-213 中英字幕（YouTube 非官方轉載）](https://www.youtube.com/playlist?list=PL22J-I2Pi-Gf0s1CGDVtt4vuvlyjLxfem)

## Lab 下載總覽

連結於 2026/10/30 驗證過（CS:APP 皆取自 [csapp.cs.cmu.edu/3e/labs.html](https://csapp.cs.cmu.edu/3e/labs.html) 的自學版）。

| Lab | 週次 | 下載 |
|---|---|---|
| Data Lab | W1、W2 | [datalab-handout.tar](https://csapp.cs.cmu.edu/3e/datalab-handout.tar)<br>[datalab.pdf（writeup）](https://csapp.cs.cmu.edu/3e/datalab.pdf) |
| Bomb Lab | W3、W4 | [bomb.tar](https://csapp.cs.cmu.edu/3e/bomb.tar)<br>[bomblab.pdf（writeup）](https://csapp.cs.cmu.edu/3e/bomblab.pdf) |
| Attack Lab | W5 | [target1.tar](https://csapp.cs.cmu.edu/3e/target1.tar)<br>[attacklab.pdf（writeup）](https://csapp.cs.cmu.edu/3e/attacklab.pdf) |
| Cache Lab | W6、W7 | [cachelab-handout.tar](https://csapp.cs.cmu.edu/3e/cachelab-handout.tar)<br>[cachelab.pdf（writeup）](https://csapp.cs.cmu.edu/3e/cachelab.pdf) |
| Shell Lab | W8、W9 | [shlab-handout.tar](https://csapp.cs.cmu.edu/3e/shlab-handout.tar)<br>[shlab.pdf（writeup）](https://csapp.cs.cmu.edu/3e/shlab.pdf) |
| Malloc Lab | W10、W11 | [malloclab-handout.tar](https://csapp.cs.cmu.edu/3e/malloclab-handout.tar)<br>[malloclab.pdf（writeup）](https://csapp.cs.cmu.edu/3e/malloclab.pdf) |
| Proxy Lab | W12、W13 | [proxylab-handout.tar](https://csapp.cs.cmu.edu/3e/proxylab-handout.tar)<br>[proxylab.pdf（writeup）](https://csapp.cs.cmu.edu/3e/proxylab.pdf) |
| Gossip Glomers | W15、W18、W20、W21、W22 | [Gossip Glomers 挑戰頁](https://fly.io/dist-sys/)<br>[Maelstrom releases（GitHub）](https://github.com/jepsen-io/maelstrom/releases) |
| 6.5840 Lab 1 MapReduce | W16、W17 | [6.5840 Lab 1 頁面](https://pdos.csail.mit.edu/6.824/labs/lab-mr.html)<br>`git clone git://g.csail.mit.edu/6.5840-golabs-2026 6.5840` |
| 6.5840 Lab 2 KV server | W19 | [6.5840 Lab 2 頁面](https://pdos.csail.mit.edu/6.824/labs/lab-kvsrv1.html) |
| 6.5840 Lab 3 Raft | W23、W24、W25、W26、W27 | [6.5840 Lab 3 頁面](https://pdos.csail.mit.edu/6.824/labs/lab-raft1.html) |
| 6.5840 Lab 4 KV Raft | W28、W29 | [6.5840 Lab 4 頁面](https://pdos.csail.mit.edu/6.824/labs/lab-kvraft1.html) |
| 6.5840 Lab 5 Sharded KV | W30 | [6.5840 Lab 5 頁面](https://pdos.csail.mit.edu/6.824/labs/lab-shard1.html) |

## 資料夾結構

```
.
├── index.html           # 進度頁（GitHub Pages / 離線都能開）
├── .nojekyll            # 讓 GitHub Pages 直接提供靜態檔
├── specs/               # 每週完整規格（目前有 W01，之後逐週補）
├── csapp-labs/          # CS:APP 官方 Labs（W1–W13）
│   ├── datalab/         # W1–W2
│   ├── bomblab/         # W3–W4
│   ├── attacklab/       # W5
│   ├── cachelab/        # W6–W7
│   ├── shelllab/        # W8–W9
│   ├── malloclab/       # W10–W11
│   └── proxylab/        # W12–W13
├── ddia-labs/           # 第二階段實作（W15–W30）
│   ├── gossip-glomers/  # Fly.io 分散式挑戰（Maelstrom）
│   ├── mit-6.5840/      # MapReduce、KV server、Raft、KV Raft
│   └── mini-lsm-kv/     # 每週小專案累積的迷你 LSM-tree KV
└── notes/               # 每週筆記
    ├── TEMPLATE.md      # 每週筆記模板
    ├── csapp/
    └── ddia/
```

每完成一週，就把上面對應的 `- [ ]` 改成 `- [x]`，並把 `index.html` 裡 `WEEKS` 資料該週的 `done` 改成 `true`。

**進度頁怎麼開：** 直接開 https://penguin-yeh.github.io/csapp-ddia-study/ （GitHub Pages，輸入密碼解鎖，同一台瀏覽器會記住）。也可以 `git clone` 後用瀏覽器打開 `index.html` 離線看。頁面上的勾選只存在本機瀏覽器，正式進度以檔案裡的 `done` 欄位為準；每週技術精讀寫在 `index.html` 的 `READINGS` 陣列，用 `week` 掛到對應的週卡片；面試準備在 `WEEKS` 的 `algo` / `sysdesign` / `behavioral` 欄位。
