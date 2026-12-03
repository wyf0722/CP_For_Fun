# Copypasta_Cpp

竞赛用 C++ 板子库（ICPC / Codeforces / AtCoder）。每个模板一个 `.cpp` 文件，可通过 `generate_snippets.py` 一键生成 VSCode snippets，比赛中输入文件名前缀补全即可粘贴整份模板。

## 目录结构

```
Copypasta_Cpp/
├── template/   # 整场比赛的代码骨架（IO 模板）
├── DS/         # 数据结构
├── Graph/      # 图论
├── Math/       # 数学
├── String/     # 字符串
├── Utils/      # 杂项工具
└── generate_snippets.py
```

## 快速上手：生成 VSCode Snippets

```bash
cd Copypasta_Cpp
uv run generate_snippets.py -d . -o cpp.json
```

- `-d`：搜索目录（默认脚本所在目录，递归扫描所有子目录）。
- `-e`：文件后缀（默认 `cpp`）。
- `-o`：输出文件（默认 `cpp.json`）。
- 文件名（去后缀）即 snippet 前缀，如输入 `DSU` 回车即展开 `DS/DSU.cpp` 全文。

把生成的 `cpp.json` 内容合并进 VSCode 用户 snippets：

```
~/Library/Application Support/Code/User/snippets/cpp.json
```

同名文件会冲突报错退出，因此各目录下文件名均不重复。`StringHash自然溢出` / `StringHash随机模数` 两个前缀含中文，补全时需切中文输入法。

## template/ — 比赛骨架

### IO_simple.cpp

新建文件的默认骨架：`solve()` + `main`、`debug(...)` 宏、IO 加速。

```cpp
#define MULTICASE 1   // 0 = 单组输入，1 = 首行读 T
void solve() {
    int n; cin >> n;
    vector<int> a(n);
    for (auto &x : a) cin >> x;
    debug(a);         // 输出 [行号] (a): {1, 2, 3}，交题前删
}
```

`debug(...)` 支持任意个数参数，能直接打印 pair / vector / map / set 等容器。

### IO_complex.cpp

加强版骨架，在 simple 基础上多了：

- `inf` / `infLL` / `MOD`（998244353，可改 1e9+7）
- `V<T>`（= `vector<T>`）、`min_heap<T>`
- 方向数组 `dx[4]` / `dy[4]`（网格 DFS/BFS 直接用）
- 二分三分：`fstTrue(lo, hi, f)` / `lstTrue(lo, hi, f)`

```cpp
// 在 [1, n] 中找第一个满足 f 的位置
int x = fstTrue(1, n, [&](int mid) { return a[mid] >= k; });

// 网格移动
for (int d = 0; d < 4; d++) {
    int nx = x + dx[d], ny = y + dy[d];
    if (nx < 0 || nx >= n || ny < 0 || ny >= m) continue;
}
```

## DS/ — 数据结构

### DSU.cpp — 并查集

路径压缩 + 按大小合并，0-indexed。

```cpp
int n, q; cin >> n >> q;
DSU d(n);
while (q--) {
    int op, x, y; cin >> op >> x >> y;
    if (op == 1) d.merge(x, y);
    else cout << (d.same(x, y) ? "Y" : "N") << '\n';
}
// d.size(x)：x 所在连通块大小；merge 返回 false 表示本来就在同一集合
```

### Fenwick.cpp — 树状数组

单点加、区间和、全局第 k 小，下标 0-based，模板参数 T。

```cpp
int n; cin >> n;
vector<long long> a(n);
for (auto &x : a) cin >> x;
Fenwick<long long> f(n);
for (int i = 0; i < n; i++) f.add(i, a[i]);

f.add(2, 5);                        // a[2] += 5
cout << f.rangeSum(1, 4) << '\n';   // sum(a[1..3])，左闭右开
cout << f.select(2) << '\n';        // 最小的 i 使前缀和 sum(0..i) > 2（第 3 小）
```

### SegmentTree.cpp — 线段树（Info 版）

AtCoder 风格，区间信息 `Info` 半幺群：需要默认构造（单位元）、`operator+`、可拷贝。单点修改 + 区间查询 + 线段树上二分，区间左闭右开。

```cpp
// 1. 定义 Info（文件里也附了此例）
struct Info {
    int x = 0;                 // 默认值 = 单位元
};
Info operator+(const Info &a, const Info &b) {
    return Info{max(a.x, b.x)};
}

// 2. 使用
int n; cin >> n;
vector<Info> init(n);
SegmentTree<Info> st(init);
st.modify(3, Info{10});                       // 单点赋值 a[3] = 10
Info res = st.rangeQuery(0, n);               // 全区间最大值
int p = st.findFirst(0, n, [](const Info &v) { return v.x >= 7; });
// [0, n) 内第一个 a[i] >= 7 的下标，不存在返回 -1；findFirst 从左往右，findLast 反向
```

### LazySegmentTree.cpp — 线段树（懒标记版）

区间修改 + 区间查询。`Info` 与 `Tag` 各自实现 `apply(Tag)`，`Info` 再实现 `operator+`。

```cpp
// 1. 定义 Tag / Info（区间加 + 区间求和）
struct Tag {
    long long x = 0;
    void apply(const Tag &t) { x += t.x; }
};
struct Info {
    long long x = 0;               // 区间和
    int len = 1;                   // 区间长度
    void apply(const Tag &t) { x += t.x * len; }
};
Info operator+(const Info &a, const Info &b) {
    return Info{a.x + b.x, a.len + b.len};
}

// 2. 使用：区间 [l, r) 加 v、查区间和
LazySegmentTree<Info, Tag> st(vector<Info>(n, Info{0, 1}));
st.rangeApply(1, 5, Tag{3});            // a[1..4] += 3
cout << st.rangeQuery(0, n).x << '\n';  // 总和
```

### SparseTable.cpp — ST 表

O(n log n) 预处理、O(1) 查询，只适合可重复贡献的运算（max/min/gcd），**不支持修改**。`query(from, to)` 为闭区间。文件里自带 `get_max` / `get_min`。

```cpp
int n; cin >> n;
vector<int> a(n);
for (auto &x : a) cin >> x;
SparseTable<int, decltype(get_min)> st(a, get_min);
cout << st.query(2, 5) << '\n';   // min(a[2..5])，闭区间
```

### Rmq.cpp — O(n) RMQ

分块 + ST 的理论最优版，`RangeMinQuery<T>`，比较器可换（默认 `less` 即区间 min）。

```cpp
vector<int> a(n);
RangeMinQuery<int> rmq(a);
cout << rmq.query(l, r) << '\n';  // min(a[l..r])，闭区间
```

日常用 `SparseTable` 即可，卡常 / 强迫症时换这个。

### MatrixSum.cpp — 二维前缀和

```cpp
int m, n; cin >> m >> n;
vector<vector<int>> mat(m, vector<int>(n));
MatrixSum ms(mat);
// 子矩阵 (x1,y1) 到 (x2-1,y2-1) 的和：左闭右开
int ans = ms.query(x1, y1, x2 + 1, y2 + 1);
```

### LazyHeap.cpp — 支持删除的堆

普通 `priority_queue` 不能删任意元素，这个用懒删除解决。`size()` / `sum()` O(1)，`T` 需可哈希、可做加减。

```cpp
LazyHeap<int> h;              // 默认大根堆
h.push(3); h.push(1); h.push(4);
h.remove(3);                  // 删除元素 3（不必在堆顶）
h.top();                      // 4，自动清理后再取
h.push_pop(5);                // push 5 再弹堆顶，滑动窗口维护 top-k 常用
// 小根堆：LazyHeap<int, greater<int>>
```

### xorTrie.cpp — 01-Trie

经典场景：给定数组，查询与 x 异或后的最大/最小值、排名。

```cpp
int n, q; cin >> n >> q;
xortrie<int> trie(31);
for (int i = 0; i < n; i++) { int x; cin >> x; trie.insert(x); }
while (q--) {
    int x; cin >> x;
    cout << trie.max(x) << ' ';          // max(x ^ a[i])
    cout << trie.min(x) << ' ';          // min(x ^ a[i])
    cout << trie.less_than(x, 100) << '\n';  // 满足 x ^ a[i] < 100 的个数
}
// trie.erase(x) 可先删再用；构造第一个参数可改位数（如 i64 值传 63）
```

## Graph/ — 图论

### BFS.cpp — 最短路 + 路径还原

模板参数 `directed` 控制有向/无向，多源 BFS 天然支持（传 sources 数组）。

```cpp
int n, m; cin >> n >> m;
BFS<false> g(n);                     // false = 无向图
for (int i = 0; i < m; i++) {
    int u, v; cin >> u >> v;
    g.add_edge(u, v);
}
vector<int> d = g.dist({1});         // 从 1 出发的距离，不可达为 -1
auto [len, path] = g.path(1, n);     // pair: 距离 + 路径节点序列；不可达为 {-1, {}}
```

### dijkstra.cpp — 堆优化 Dijkstra

tourist 版，`digraph` / `undigraph` 二选一。

```cpp
int n, m; cin >> n >> m;
digraph<long long> g(n);             // 无向换 undigraph<long long>
for (int i = 0; i < m; i++) {
    int u, v; long long w; cin >> u >> v >> w;
    g.add(u, v, w);
}
vector<long long> d = dijkstra(g, 0);
// 不可达为 numeric_limits<long long>::max()，判一下再输出
```

### Tarjan.cpp — 无向图求桥

裸函数式板子：文件里的 `g / dfn / low / bridges` 是示例全局变量，粘进 `main` 前要自己按数据范围开好并读图。

```cpp
int n, m; cin >> n >> m;
vector<vector<int>> g(n);
for (int i = 0; i < m; i++) {
    int u, v; cin >> u >> v;
    g[u].push_back(v); g[v].push_back(u);
}
vector<int> dfn(n), low(n);
vector<vector<int>> bridges;
int t = 0;
// tarjan 函数原样拷入，之后：
for (int i = 0; i < n; i++) if (!dfn[i]) tarjan(i, -1);
cout << bridges.size() << '\n';   // 每座桥 {u, v}
```

## Math/ — 数学

### Math.cpp — 筛 + 组合数 + 快速幂

常量 `MX = 1e5 + 10`（`prime` / `is_prime` 全局生效），`MOD` 默认 1e9+7。

```cpp
// 质数判定（值 <= 1e5）
is_prime[x];
prime[i];                        // 第 i 个质数

// 组合数（b 较小时用，防溢出写法）
C(10, 3);                        // = 120

// 带模快速幂
power(2, 100);                   // 2^100 mod 1e9+7
```

### Comb.cpp — 模整数 + 组合数表

`Z = ModInt<998244353>`，含 32/64 位模整数模板，`comb` 全局对象自动扩表。

```cpp
using Z = ModInt<998244353>;     // 文件里已定义 P = 998244353

Z ans = 1;
for (int i = 0; i < n; i++) ans *= i + 1;   // 阶乘，自动取模
Z x = Z(2).inv();                 // 模逆元（mod 为质数）

comb.binom(n, k);                 // C(n, k) mod 998244353
comb.fac(n); comb.invfac(n); comb.inv(n);
// n < m 或 m < 0 时 binom 返回 0，无需特判
```

### Primes.cpp — 线性筛封装

构造一次 `Primes(n)`，同时拿到质数表、最小质因子、质因数分解。

```cpp
// 文件里已有全局 primes(MX)，MX = 1e5 + 10
int x; cin >> x;
auto factors = primes.factorise(x);   // [(质因子, 次数), ...]
for (auto [p, c] : factors) cout << p << '^' << c << ' ';
primes.primes[0];                     // 第一个质数 2
primes.lpf[x];                        // x 的最小质因子
```

### Palindromic.cpp — 预生成回文数

全局 `pal` 在 main 前已按升序生成好（1 到 9 位全部回文数），直接二分。

```cpp
// 统计 [1, n] 内回文数个数
cin >> n;
cout << upper_bound(pal.begin(), pal.end(), n) - pal.begin() << '\n';

// 找 >= n 的最小回文数
*lower_bound(pal.begin(), pal.end(), n);
```

## String/ — 字符串

### KMP.cpp — 前缀函数 + 匹配

```cpp
string text, pattern;
cin >> text >> pattern;

vector<int> occ = find_occurrences(text, pattern);
// pattern 在 text 中所有出现起点（0-indexed）
cout << occ.size() << '\n';

vector<int> pi = prefix_function(pattern);
// pi[i] = pattern[0..i] 的最长相等前后缀长度
// 求循环节：len - pi[len-1] 整除 len 时，最短循环节为 len - pi[len-1]
```

### zFunction.cpp — Z 函数

```cpp
string s; cin >> s;
vector<int> z = zFunction(s);
// z[0] = s.size()，z[i] = s 与 s[i..] 的 LCP 长度
// 用途：匹配（z[i + m] == m）、拼接技巧（s + '#' + t 后跑一遍）
```

### Trie.cpp — 数组 Trie

nealwu 版，静态数组存儿子，比 map 版快。

```cpp
array_trie<> t;                 // 默认小写字母 26 个
t.add("apple");
t.add("app");
t.count_starting_with("app", true);   // 以 "app" 为前缀（含自身）的单词数 = 2
t.count_prefixes("apple", false);     // "apple" 的前缀中有几个是完整单词
t.erase("app");                       // 删除一个单词
// words_here / starting_with 也可经 t.nodes[node] 直接读
```

### StringHash自然溢出.cpp — ULL 哈希

代码最短的哈希，用 ULL 自然溢出代替取模。**`get(l, r)` 下标从 1 开始**。比赛可写但可能被构造数据卡。

```cpp
string s; cin >> s;
StringHash sh(s);
// 子串 s[l..r]（1-indexed）的哈希值
sh.get(2, 4);
// 判断两个子串是否相等
sh.substr(1, 3, 5, 7);          // s[1..3] == s[5..7] ?
```

### StringHash随机模数.cpp — 随机模数哈希

每次运行随机 base/mod，防针对性 hack。文件内含单模 `StringHash` 与双模 `DoubleHash`。

```cpp
string s; cin >> s;
StringHash sh(s);               // 自动用随机 SINGLE_MOD / SINGLE_BASE
sh.query(2, 4);                 // 子串哈希，1-indexed，同上

// 对抗性强的题用双模，返回 pair<long long, long long>
DoubleHash dh(s);
auto h = dh.query(2, 4);
// 比较两个子串：两个哈希值都相等才判相等
```

## Utils/ — 工具

### Discrete.cpp — 离散化

```cpp
int n; cin >> n;
vector<int> a(n);
Discrete<int> d;
for (auto &x : a) { cin >> x; d.add(x); }
d.init();                       // 排序去重，必须在所有 add 之后
for (auto &x : a) x = d.query(x);   // 值 -> 排名（0-indexed）
// d[k]：排名 k 对应的原值；d.size()：去重后个数
```

### Modnum.cpp — 任意模数整数

ecnerwala 的 `modnum<P>`，模数非质数也能安全做 `+ - *`（除法要求逆元存在）。

```cpp
using Z = modnum<1'000'000'007>;   // 文件里已定义
Z a = 5, b = 3;
Z c = a * b - a / b;               // 全自动取模
Z inv = a.inv();                   // 逆元（需 gcd(a, P) == 1）

// 文件还附了 mod_constraint：合并 "x ≡ r1 (mod m1)" 类约束（CRT）
mod_constraint<long long> c1{2, 5}, c2{3, 7};
auto merged = c1 & c2;             // x ≡ 23 (mod 35)
```

### Mint.cpp — 常用质数模整数

与 `Modnum.cpp` 定位类似，另有 Barrett 约减和运行时确定模数的 `DynModInt`。

```cpp
using Z = ModInt<1000000007>;      // 文件里已定义 Z
Z ans = 1;
for (int i = 0; i < n; i++) ans *= 2;

// 运行时才知道模数时：
// DynModInt<0> x;  x.set_mod(m);  （同一 Id 共用一个模数，换模数换 Id）
```

### tensor.cpp — N 维数组

tourist 版多维数组，统一索引检查 + 值传递语义，替代手写嵌套 vector。

```cpp
int n, m, k; cin >> n >> m >> k;
tensor<int, 3> t({n, m, k}, 0);   // 形状 + 初始值
t[{1, 2, 3}] = 5;                 // 整组下标访问
t[1][2][3] = 6;                   // 链式访问
// 2 维：tensor<int, 2> g({n, m}, inf);
```

### y_combinator.cpp — lambda 递归

让匿名 lambda 调用自己，DFS 不用单独写函数。

```cpp
auto dfs = y_combinator([&](auto self, int u, int fa) -> void {
    for (int v : g[u]) {
        if (v == fa) continue;
        self(v, u);               // self 即递归入口
    }
});
dfs(0, -1);
```

### reverse_comparator.cpp — 反转比较器

把任意比较器变成它的反序，不用手写第二种比较。文件里附了 sort / priority_queue 两例。

```cpp
vector<int> v = {1, 3, 2};
auto cmp = [](int x, int y) { return x < y; };
sort(v.begin(), v.end(), reverse_comparator(cmp));   // 降序 {3, 2, 1}

// 大根堆转小根堆同理
priority_queue<int, vector<int>, decltype(reverse_comparator(cmp))> pq;
```

## 维护约定

- 新增模板：放入对应分类目录，文件名保持全局唯一（snippet 前缀冲突会直接报错）。
- 模板须自包含（不依赖其他文件的 `using` / 宏），方便单独粘贴。
- 改完跑一次 `uv run generate_snippets.py` 重新生成 snippets。
