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

## 優先探索（DFS, BFS）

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
# 深さ優先(DFS)
```c++

//タイムスタンプ
vector<int> first_time;
vector<int> last_time;

vector<bool> seen; //確認済みか否か

void dfs(const Graph &G, int v, int &stamp){

    first_time = stamp;
    
    seen[v] = true;
    for(auto next_v : G[v]){ //vの中身が数字とは限らないため、auto型
        if(seen[next_v]) continue; //訪問済みなら無視
        dfs(G, next_v); 
    }

    last_time = stamp;
}
```

# グリッドマップ
```C++

```
# 幅優先(BFS)
```c++
vector<int> seen(Edge, -1);
queue<bool> que;

void bfs(const Graph &G, int v){

    seen[0] = 0;
    que.push(0);

    while(!que.empt()){ //queが空になるまで繰り返し
        
        //queの先頭を取り出す
        int v = que.front();
        que.pop()
    
        for(auto next_v : G[v]){ //vの中身が数字とは限らないため、auto型

            if(seen[next_v] != -1) continue; //訪問済みなら無視
            seem[next_v] = seen[v] + 1;
            que.push(nv); 
        }      
    }
}
```

# グリッドマップ
```C++