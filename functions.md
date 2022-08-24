std名前空間に用意されているクラスの使い道

# map (連想配列)
```cpp
std::map<key, value>
```
`key`で内部が2分木でソートされており、値の取り出しは`log(N)`。
```cpp
map<string, int> mp; //変数宣言

mp["A"] = 1; // key: A に value: 1を格納 (参照時に要素自動追加)

cout << mp["B"] << endl; // 存在しないkey指定の場合 0 を返す

mp.erase("A"); // 要素の削除
```

# set (順序付集合)
```cpp
std::set<int>
```
要素が自動でソートされており、要素のアクセス、追加・削除は`log(N)`。
```cpp
set<int> st; // 変数宣言

st.insert(1); // 要素追加

auto itr = st.find(1); // 要素のイテレータを検索
```
なお、`set`は要素重複を許さないため、重複を許したい場合は`multiset`を使用。