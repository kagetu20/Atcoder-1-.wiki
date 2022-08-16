### C++
***


## 基本形態

```c++
#include <bits/stdc++.h>

using namespace std;
using ll = long long;
int main(){

    return 0;
}
```

## 二分探索
//ベクター内の数値（ソート済み）のうちで、"Key"以上で最小の数字を返す
//"Key"以下で最大の数字を返したい時は、"ok"と"ng"を入れ替える
```C++

bool is_OK(vector<int> v, int index, int key){

    if(v[index] >= key) return true;
    else return false;
}

int binary_search(vector<int> v,int key){
    
    int ng = -1;
    int ok = v.size();

    while(abs(ok - ng) > 1){
        int mid = (ok + ng)/2;
        if(is_OK(v, mid, key)) ok = mid;
        else ng = mid;
    } 

    return ok;
}
```

## DFS

# グラフの表現
```C++
using Graph = vector<vector<int>>;

int main() {
    // 頂点数と辺数
    int Vertex, Edge; cin >> Vertex >> Edge;

    // グラフ
    Graph G(Vertex);
    for (int i = 0; i < Edge; ++i) {
        int from, to;
        cin >> from >> to;
        G[from].push_back(to);
        G[to].push_back(from);//有向グラフならこの行は削除
    }
    return 0;
}

```

# グリッドマップ
```C++