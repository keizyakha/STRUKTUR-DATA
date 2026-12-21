# <h1 align="center">Laporan Praktikum Modul 14 - GRAPH </h1>
<p align="center"> Keizya Khairunnisa - 109082500134</p>

## Dasar Teori

## 1. Graph

Graph adalah himpunan tidak kosong dari node (vertex) dan garis penghubung (edge) [1]. Contoh sederhananya adalah tempat kost dan Common Lab sebagai node, dengan jalan yang menghubungkan keduanya sebagai edge [1]. Secara matematis, graph biasa ditulis sebagai G = (V, E), dengan V adalah himpunan vertex dan E adalah himpunan edge [2].

## 2. Jenis Graph

Graph berarah (directed graph) adalah graph yang setiap edge-nya punya arah, jadi node A yang terhubung ke B belum tentu terhubung balik dari B ke A [1]. Graph tidak berarah (undirected graph) adalah graph yang edge-nya menghubungkan node tanpa arah, sehingga hubungan A dan B otomatis berlaku bolak-balik [1]. Pada edge juga bisa ditambahkan beban atau nilai, misalnya panjang jalan atau biaya transportasi [1].

## 3. Ketetanggaan

Node A bertetangga dengan node B jika keduanya dihubungkan langsung oleh sebuah edge [1]. Informasi ketetanggaan ini dibutuhkan untuk berbagai proses, seperti mencari lintasan terpendek dan mengubah graph menjadi tree [1].

## 4. Representasi Graph

Ada dua cara standar untuk merepresentasikan graph, yaitu adjacency list dan adjacency matrix [2]. Pada modul, matriks ketetanggaan berukuran n x n dengan n adalah jumlah node, dan dapat diimplementasikan dengan array 2 dimensi atau multi linked list [1]. Untuk graph tak berbobot, matriks ketetanggaan hanya membutuhkan satu bit per entri [2]. Sementara itu, representasi adjacency list memakai ruang sebesar Θ(|V| + |E|) [4], jadi lebih hemat untuk graph yang edge-nya sedikit.

Representasi multilist pada praktikum ini menyimpan `info`, `visited`, `firstEdge`, dan `Next` pada setiap node, serta `Node` dan `Next` pada setiap edge [1]. Multilist dipilih karena sifat list yang dinamis, sehingga data yang ditangani juga bisa bertambah atau berkurang [1].

## 5. Breadth First Search (BFS)

BFS menelusuri graph dengan mengunjungi node awal (depth 0), lalu depth 1, depth 2, dan seterusnya, dengan kunjungan tiap level dimulai dari kiri ke kanan [1]. Cara kerjanya mengunjungi node awal dan memasukkannya ke queue FIFO, lalu berulang kali mengambil satu node dari queue, mengunjungi tetangganya yang belum dikunjungi, dan memasukkan node yang baru dikunjungi itu ke queue [2]. Karena frontier-nya berupa queue first-in, first-out (FIFO), penelusuran ini bersifat breadth-first [3]. Pada algoritma di modul, node ditandai dengan `visited` agar tidak diproses dua kali [1].

## 6. Depth First Search (DFS)

DFS menelusuri graph dengan mengunjungi node awal, lalu masuk sedalam mungkin ke node-node berikutnya secara rekursif [1]. Berbeda dengan BFS, DFS mengikuti satu jalur sedalam mungkin sebelum backtracking [2]. DFS bisa ditulis dengan stack eksplisit seperti pseudocode di modul [1], atau secara rekursif dengan memanfaatkan call stack [3]. Karena urutan kunjungan bergantung pada urutan tetangga dan cara implementasinya, hasil DFS bisa berbeda antara versi rekursif dan versi stack, meski keduanya tetap DFS.


## Guided 1 

#### graph.h

source code 
```C++
#ifndef GRAPH_H
#define GRAPH_H
#include <iostream>

using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode
{
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge
{
    adrNode Node;
    adrEdge Next;
};

struct Graph
{
    adrNode First;    
};

void CreateGraph(Graph &G);
adrNode AlokasiNode(infoGraph data);
adrEdge AlokasiEdge(adrNode nodeTujuan);
void InsertNode(Graph &G, infoGraph data);
adrNode FindNode(Graph G, infoGraph data);
void ConnectNode(Graph &G, infoGraph info1, infoGraph info2);
void DisconnectNode(adrNode Node1, adrNode Node2);
void DeleteNode(Graph &G, infoGraph X);
void PrintInfoGraph(Graph G);
void ResetVisited(Graph &G);
void PrintBFS(Graph G, infoGraph StartInfo);
void PrintDFS(Graph G, infoGraph StartInfo);

#endif  
```

#### graph.cpp

source code 
```C++  
#include "graph.h"
#include <iostream>
#include <queue> //library queue untuk BFS
#include <stack> //library stack untuk DFS

using namespace std;

// prosedur untuk mengeset first dari graph sebagai NULL
void CreateGraph(Graph &G)
{
    G.First = NULL;
}

// alokasi Node baru
adrNode AlokasiNode(infoGraph data)
{
    adrNode nodeBaru = new ElmNode;
    nodeBaru->info = data;
    nodeBaru->visited = 0; // isinya 0/1
    nodeBaru->firstEdge = NULL;
    nodeBaru->Next = NULL;
    return nodeBaru;
}

// alokasi Edge baru
adrEdge AlokasiEdge(adrNode nodeTujuan)
{
    adrEdge edgeBaru = new ElmEdge;
    edgeBaru->Node = nodeTujuan;
    edgeBaru->Next = NULL;
    return edgeBaru;
}

// Menambahkan Node ke dalam Graph
void InsertNode(Graph &G, infoGraph data)
{
    adrNode nodeBaru = AlokasiNode(data);
    if (G.First == NULL)
    {
        G.First = nodeBaru;
    }
    else
    {
        // konsepnya insert last
        adrNode nodeBantu = G.First;
        while (nodeBantu->Next != NULL)
        {
            nodeBantu = nodeBantu->Next;
        }
        nodeBantu->Next = nodeBaru;
    }
}

// function untuk mencari alamat Node berdasarkan infonya
adrNode FindNode(Graph G, infoGraph data)
{
    adrNode nodeBantu = G.First;
    while (nodeBantu != NULL)
    {
        if (nodeBantu->info == data)
        {
            return nodeBantu;
        }
        nodeBantu = nodeBantu->Next;
    }
    return NULL;
}

// prosedur untuk menghubungkan dua Node (Undirected Graph)
void ConnectNode(Graph &G, infoGraph info1, infoGraph info2)
{
    adrNode node1 = FindNode(G, info1);
    adrNode node2 = FindNode(G, info2);

    if (node1 != NULL && node2 != NULL)
    {
        // Hubungkan node1 ke node2
        adrEdge Edge1 = AlokasiEdge(node2);
        Edge1->Next = node1->firstEdge; // Insert First pada list edge
        node1->firstEdge = Edge1;

        // Hubungkan node2 ke node1 (Karena Undirected/Bolak-balik)
        adrEdge Edge2 = AlokasiEdge(node1);
        Edge2->Next = node2->firstEdge;
        node2->firstEdge = Edge2;
    }
    else
    {
        cout << "Node tidak ditemukan!" << endl;
    }
}

// prosedur untuk memutuskan hubungan dua node
void DisconnectNode(adrNode node1, adrNode node2)
{
    if (node1 != NULL && node2 != NULL)
    {
        adrEdge edgeBantu = node1->firstEdge;
        adrEdge PrevE = NULL;

        // Cari edge yang mengarah ke node2 di dalam list milik node1
        while (edgeBantu != NULL && edgeBantu->Node != node2)
        {
            PrevE = edgeBantu;
            edgeBantu = edgeBantu->Next;
        }

        if (edgeBantu != NULL)
        { // jika Edge ditemukan
            if (PrevE == NULL)
            {
                // Hapus edge pertama
                node1->firstEdge = edgeBantu->Next;
            }
            else
            {
                // Hapus edge di tengah/akhir
                PrevE->Next = edgeBantu->Next;
            }
            delete edgeBantu;
        }
    }
}

// prosedur untuk menghapus Node X beserta semua edge yang berhubungan dengannya
void DeleteNode(Graph &G, infoGraph X)
{
    // 1. Cari Node yang akan dihapus (nodeHapus)
    adrNode nodeHapus = FindNode(G, X);
    if (nodeHapus == NULL)
    {
        cout << "Node tidak ditemukan." << endl;
        return;
    }

    // 2. Hapus semua Edge yang MENGARAH ke nodeHapus (Incoming Edges)
    // cek setiap node di graph, apakah punya edge ke nodeHapus
    adrNode nodeLainnya = G.First;
    while (nodeLainnya != NULL)
    {
        DisconnectNode(nodeLainnya, nodeHapus); // putus hubungan nodeLainnya ke nodeHapus
        nodeLainnya = nodeLainnya->Next;
    }

    // 3. Hapus semua Edge yang KELUAR dari nodeHapus (Outgoing Edges)
    // Deallokasi list edge milik nodeHapus
    adrEdge edgeBantu = nodeHapus->firstEdge;
    while (edgeBantu != NULL)
    {
        adrEdge tempE = edgeBantu;
        edgeBantu = edgeBantu->Next;
        delete tempE;
    }
    nodeHapus->firstEdge = NULL;

    // 4. Hapus nodeHapus dari List Utama Graph
    if (G.First == nodeHapus)
    {
        // jika nodeHapus di awal
        G.First = nodeHapus->Next;
    }
    else
    {
        // jika nodeHapus di tengah/akhir
        adrNode nodeBantu = G.First;
        while (nodeBantu->Next != nodeHapus)
        {
            nodeBantu = nodeBantu->Next;
        }
        nodeBantu->Next = nodeHapus->Next;
    }

    // 5. delete nodeHapus
    delete nodeHapus;
}

// Menampilkan isi Graph (Adjacency List)
void PrintInfoGraph(Graph G)
{
    adrNode nodeBantu = G.First;
    while (nodeBantu != NULL)
    {
        cout << "Node " << nodeBantu->info << " terhubung ke: ";
        adrEdge edgeBantu = nodeBantu->firstEdge;
        while (edgeBantu != NULL)
        {
            cout << edgeBantu->Node->info << " "; // Akses info dari node tujuan
            edgeBantu = edgeBantu->Next;
        }
        cout << endl;
        nodeBantu = nodeBantu->Next;
    }
}

// Reset status visited sebelum traversal
void ResetVisited(Graph &G)
{
    adrNode nodeReset = G.First;
    while (nodeReset != NULL)
    {
        nodeReset->visited = 0;
        nodeReset = nodeReset->Next;
    }
}

// traversal Breadth First Search / BFS (Menggunakan Queue)
void PrintBFS(Graph G, infoGraph StartInfo)
{
    ResetVisited(G);
    adrNode StartNode = FindNode(G, StartInfo);

    if (StartNode == NULL)
        return;

    queue<adrNode> Qyu;

    // Enqueue start
    Qyu.push(StartNode);
    StartNode->visited = 1;

    cout << "BFS Traversal: ";
    while (!Qyu.empty())
    {
        adrNode nodeBantu = Qyu.front();
        Qyu.pop();
        cout << nodeBantu->info << " - ";

        // Cek semua tetangga atau edge nya
        adrEdge edgeBantu = nodeBantu->firstEdge;
        while (edgeBantu != NULL)
        {
            if (edgeBantu->Node->visited == 0)
            {
                edgeBantu->Node->visited = 1;
                Qyu.push(edgeBantu->Node);
            }
            edgeBantu = edgeBantu->Next;
        }
    }
    cout << endl;
}

// Traversal Depth First Search / DFS (Menggunakan Stack)
void PrintDFS(Graph G, infoGraph StartInfo)
{
    ResetVisited(G);
    adrNode StartNode = FindNode(G, StartInfo);

    if (StartNode == NULL)
        return;

    stack<adrNode> Stak;

    Stak.push(StartNode);

    cout << "DFS Traversal: ";
    while (!Stak.empty())
    {
        adrNode nodeBantu = Stak.top();
        Stak.pop();

        if (nodeBantu->visited == 0)
        {
            nodeBantu->visited = 1;
            cout << nodeBantu->info << " - ";

            // masukkan tetangga ke stack
            adrEdge edgeBantu = nodeBantu->firstEdge;
            while (edgeBantu != NULL)
            {
                if (edgeBantu->Node->visited == 0)
                {
                    Stak.push(edgeBantu->Node);
                }
                edgeBantu = edgeBantu->Next;
            }
        }
    }
    cout << endl;
}
```

#### main.cpp

source code 
```C++
main cpp

#include "graph.h"
#include <iostream>
#include <queue>
#include <stack>
using namespace std;

int main()
{
    Graph G;
    CreateGraph(G);

    InsertNode(G, 'A');
    InsertNode(G, 'B');
    InsertNode(G, 'C');
    InsertNode(G, 'D');
    InsertNode(G, 'E');
    InsertNode(G, 'F');

    // Hubungkan antar node
    ConnectNode(G, 'A', 'B');
    ConnectNode(G, 'A', 'D');
    ConnectNode(G, 'B', 'C');
    ConnectNode(G, 'D', 'C');
    ConnectNode(G, 'B', 'E');
    ConnectNode(G, 'C', 'E');
    ConnectNode(G, 'C', 'F');
    ConnectNode(G, 'E', 'F');

    cout << "=== REPRESENTASI ADJACENCY LIST ===" << endl;
    PrintInfoGraph(G);
    cout << endl;

    cout << "=== HASIL TRAVERSAL ==" << endl;
    PrintBFS(G, 'A');
    PrintDFS(G, 'A');
    cout << endl;

    cout << "=== HAPUS NODE E ===" << endl;
    DeleteNode(G, 'E');
    if (FindNode(G, 'E') == NULL)
    {
        cout << "Node E berhasil terhapus" << endl;
    }
    else
    {
        cout << "Node E tidak berhasil terhapus" << endl;
    }
    cout << endl;

    cout << "=== REPRESENTASI ADJACENCY LIST ===" << endl;
    PrintInfoGraph(G);
    cout << endl;

    cout << "=== HASIL TRAVERSAL ===" << endl;
    PrintBFS(G, 'A');
    PrintDFS(G, 'A');
    return 0;
}
```
### Output Guided  1 :

![Screenshot Output Guided](https://github.com/keizyakha/STRUKTUR-DATA/blob/main/MODUL14/Screenshot_Output_Guided1.png)

penjelasan guided 1

Program ini membuat graph tidak berarah dengan multilist, di mana setiap node punya daftar edge ke tetangganya. Fungsinya mencakup menambah dan menghapus node, menghubungkan dan memutus node, menampilkan isi graph, serta menelusurinya dengan BFS (pakai queue, per level) dan DFS (pakai stack, sedalam mungkin), dengan visited agar node tidak dicetak dua kali. Di main, graph dibuat dari node A sampai F, ditelusuri dari A, lalu node E dihapus dan graph ditelusuri lagi.


## Unguided 

### 1. Buatlah ADT Graph tidak berarah file "graph.h":
```Text
Type infoGraph: char
Type adrNode : pointer to ElmNode
Type adrEdge : pointer to ElmNode
Type ElmNode <
    info : infoGraph
    visited : integer
    firstEdge : adrEdge
    Next : adrNode
>
Type ElmEdge <
    Node : adrNode
    Next : adrEdge
>
Type Graph <
    first : adrNode
>
procedure CreateGraph (input/output G : Graph)
procedure InsertNode (input/output G : Graph,
    input X : infotype)
procedure ConnectNode (input/output N1, N2 : adrNode)
procedure PrintInfoGraph (input G : Graph)
```
Buatlah implementasi ADT Graph pada file “graph.cpp” dan cobalah hasil implementasi ADT pada file “main.cpp”. 

source code unguided soal 1
#### graph.h
```C++
#ifndef GRAPH_H_INCLUDE
#define GRAPH_H_INCLUDE

#include <iostream>
using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode {
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge {
    adrNode Node;
    adrEdge Next;
};

struct Graph {
    adrNode first;
};

void CreateGraph(Graph &G);
void InsertNode(Graph &G, infoGraph X);
void ConnectNode(adrNode N1, adrNode N2);
void PrintInfoGraph(Graph G);

// fungsi bantu: cari node berdasarkan info
adrNode FindNode(Graph G, infoGraph X);

#endif
```

#### graph.cpp
```C++
#include "graph.h"

// ---------- Alokasi (fungsi bantu) ----------
static adrNode AllocateNode(infoGraph X) {
    adrNode P = new ElmNode;
    P->info = X;
    P->visited = 0;
    P->firstEdge = NULL;
    P->Next = NULL;
    return P;
}

static adrEdge AllocateEdge(adrNode N) {
    adrEdge E = new ElmEdge;
    E->Node = N;
    E->Next = NULL;
    return E;
}

// tambah edge di akhir list edge milik N
static void InsertLastEdge(adrNode N, adrNode Tujuan) {
    adrEdge E = AllocateEdge(Tujuan);
    if (N->firstEdge == NULL) {
        N->firstEdge = E;
    } else {
        adrEdge Q = N->firstEdge;
        while (Q->Next != NULL) {
            Q = Q->Next;
        }
        Q->Next = E;
    }
}

// ---------- ADT Graph ----------
void CreateGraph(Graph &G) {
    G.first = NULL;
}

// insert node di akhir list node
void InsertNode(Graph &G, infoGraph X) {
    adrNode P = AllocateNode(X);
    if (G.first == NULL) {
        G.first = P;
    } else {
        adrNode Q = G.first;
        while (Q->Next != NULL) {
            Q = Q->Next;
        }
        Q->Next = P;
    }
}

adrNode FindNode(Graph G, infoGraph X) {
    adrNode P = G.first;
    while (P != NULL) {
        if (P->info == X) {
            return P;
        }
        P = P->Next;
    }
    return NULL;
}

// graph tidak berarah: N1 -> N2 dan N2 -> N1
void ConnectNode(adrNode N1, adrNode N2) {
    if (N1 == NULL || N2 == NULL) {
        return;
    }
    InsertLastEdge(N1, N2);
    InsertLastEdge(N2, N1);
}

void PrintInfoGraph(Graph G) {
    adrNode P = G.first;
    while (P != NULL) {
        cout << P->info << " : ";
        adrEdge E = P->firstEdge;
        while (E != NULL) {
            cout << E->Node->info << " ";
            E = E->Next;
        }
        cout << endl;
        P = P->Next;
    }
}
```

#### main.cpp
```C++
#include "graph.h"

int main() {
    Graph G;
    CreateGraph(G);

    // node A sampai H (Gambar 14-14)
    for (char c = 'A'; c <= 'H'; c++) {
        InsertNode(G, c);
    }

    // edge (tidak berarah)
    ConnectNode(FindNode(G, 'A'), FindNode(G, 'B'));
    ConnectNode(FindNode(G, 'A'), FindNode(G, 'C'));
    ConnectNode(FindNode(G, 'B'), FindNode(G, 'D'));
    ConnectNode(FindNode(G, 'B'), FindNode(G, 'E'));
    ConnectNode(FindNode(G, 'C'), FindNode(G, 'F'));
    ConnectNode(FindNode(G, 'C'), FindNode(G, 'G'));
    ConnectNode(FindNode(G, 'D'), FindNode(G, 'H'));
    ConnectNode(FindNode(G, 'E'), FindNode(G, 'H'));
    ConnectNode(FindNode(G, 'F'), FindNode(G, 'H'));
    ConnectNode(FindNode(G, 'G'), FindNode(G, 'H'));

    PrintInfoGraph(G);
    return 0;
}
```

### Output Unguided soal 1 :

![Screenshot Output Unguided](https://github.com/keizyakha/STRUKTUR-DATA/blob/main/MODUL14/Screenshot_Output_soal1.png)


penjelasan unguided 1

Program ini membuat graph tidak berarah dengan multilist, jadi setiap node punya daftar edge ke tetangganya. CreateGraph mengosongkan graph, InsertNode menambah node baru di akhir daftar, dan ConnectNode menghubungkan dua node dengan membuat edge di kedua arah (A ke B dan B ke A) karena graph-nya tidak berarah. PrintInfoGraph menampilkan tiap node beserta tetangganya. Di main, aku buat node A sampai H lalu hubungkan sesuai gambar, dan hasilnya sama dengan gambar graph di modul.

### 2. Buatlah prosedur untuk menampilkanhasil penelusuran DFS. prosedur PrintDFS (Graph G, adrNode N); 


source code unguided 2
#### graph.h
```C++
#ifndef GRAPH_H_INCLUDE
#define GRAPH_H_INCLUDE

#include <iostream>
using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode {
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge {
    adrNode Node;
    adrEdge Next;
};

struct Graph {
    adrNode first;
};

void CreateGraph(Graph &G);
void InsertNode(Graph &G, infoGraph X);
void ConnectNode(adrNode N1, adrNode N2);
void PrintInfoGraph(Graph G);

// fungsi bantu: cari node berdasarkan info
adrNode FindNode(Graph G, infoGraph X);

// TAMBAHAN sesuai soal no 2
void PrintDFS(Graph G, adrNode N);

#endif
```

#### graph.cpp
```C++
#include "graph.h"

//  Alokasi (fungsi bantu) 
static adrNode AllocateNode(infoGraph X) {
    adrNode P = new ElmNode;
    P->info = X;
    P->visited = 0;
    P->firstEdge = NULL;
    P->Next = NULL;
    return P;
}

static adrEdge AllocateEdge(adrNode N) {
    adrEdge E = new ElmEdge;
    E->Node = N;
    E->Next = NULL;
    return E;
}

// tambah edge di akhir list edge milik N
static void InsertLastEdge(adrNode N, adrNode Tujuan) {
    adrEdge E = AllocateEdge(Tujuan);
    if (N->firstEdge == NULL) {
        N->firstEdge = E;
    } else {
        adrEdge Q = N->firstEdge;
        while (Q->Next != NULL) {
            Q = Q->Next;
        }
        Q->Next = E;
    }
}

// ADT Graph 
void CreateGraph(Graph &G) {
    G.first = NULL;
}

// insert node di akhir list node
void InsertNode(Graph &G, infoGraph X) {
    adrNode P = AllocateNode(X);
    if (G.first == NULL) {
        G.first = P;
    } else {
        adrNode Q = G.first;
        while (Q->Next != NULL) {
            Q = Q->Next;
        }
        Q->Next = P;
    }
}

adrNode FindNode(Graph G, infoGraph X) {
    adrNode P = G.first;
    while (P != NULL) {
        if (P->info == X) {
            return P;
        }
        P = P->Next;
    }
    return NULL;
}

// graph tidak berarah: N1 -> N2 dan N2 -> N1
void ConnectNode(adrNode N1, adrNode N2) {
    if (N1 == NULL || N2 == NULL) {
        return;
    }
    InsertLastEdge(N1, N2);
    InsertLastEdge(N2, N1);
}

void PrintInfoGraph(Graph G) {
    adrNode P = G.first;
    while (P != NULL) {
        cout << P->info << " : ";
        adrEdge E = P->firstEdge;
        while (E != NULL) {
            cout << E->Node->info << " ";
            E = E->Next;
        }
        cout << endl;
        P = P->Next;
    }
}

//  TAMBAHAN sesuai no 2: DFS 

// set semua visited = 0 sebelum penelusuran
static void ResetVisited(Graph G) {
    adrNode P = G.first;
    while (P != NULL) {
        P->visited = 0;
        P = P->Next;
    }
}

// kunjungi node, lalu telusuri tetangganya secara rekursif (sedalam mungkin)
static void DFS(adrNode N) {
    N->visited = 1;
    cout << N->info << " ";
    adrEdge E = N->firstEdge;
    while (E != NULL) {
        if (E->Node->visited == 0) {
            DFS(E->Node);
        }
        E = E->Next;
    }
}

void PrintDFS(Graph G, adrNode N) {
    if (N == NULL) {
        return;
    }
    ResetVisited(G);
    DFS(N);
    cout << endl;
} 
```

#### main.cpp
```C++
#include "graph.h"

int main() {
    Graph G;
    CreateGraph(G);

    // node A sampai H (Gambar 14-14)
    for (char c = 'A'; c <= 'H'; c++) {
        InsertNode(G, c);
    }

    // edge (tidak berarah)
    ConnectNode(FindNode(G, 'A'), FindNode(G, 'B'));
    ConnectNode(FindNode(G, 'A'), FindNode(G, 'C'));
    ConnectNode(FindNode(G, 'B'), FindNode(G, 'D'));
    ConnectNode(FindNode(G, 'B'), FindNode(G, 'E'));
    ConnectNode(FindNode(G, 'C'), FindNode(G, 'F'));
    ConnectNode(FindNode(G, 'C'), FindNode(G, 'G'));
    ConnectNode(FindNode(G, 'D'), FindNode(G, 'H'));
    ConnectNode(FindNode(G, 'E'), FindNode(G, 'H'));
    ConnectNode(FindNode(G, 'F'), FindNode(G, 'H'));
    ConnectNode(FindNode(G, 'G'), FindNode(G, 'H'));

    PrintInfoGraph(G);

    // TAMBAHAN sesuai no 2
    cout << endl << "DFS dari A: ";
    PrintDFS(G, FindNode(G, 'A'));

    return 0;
}
```

### Output Unguided 2 :

![Screenshot Output Unguided](https://github.com/keizyakha/STRUKTUR-DATA/blob/main/MODUL14/Screenshot_Output_soal2.png)

penjelasan unguided 2

PrintDFS menelusuri graph dengan Depth First Search mulai dari node yang dikirim, misalnya A. Prosesnya cetak node yang sedang dikunjungi, lalu langsung pindah ke tetangga yang belum dikunjungi, begitu terus sampai buntu, baru mundur dan mencoba tetangga lain. Caranya pakai rekursi, dan kolom visited dipakai agar node yang sudah dicetak tidak dikunjungi lagi. Sebelum mulai, semua visited direset ke 0. Hasilnya A B D H E F C G, sama dengan contoh di modul.



## 3. Buatlah prosedur untuk menampilkanhasil penelusuran DFS. prosedur PrintBFS (Graph G, adrNode N); 


source code unguided 3
#### graph.h
```C++
#ifndef GRAPH_H_INCLUDE
#define GRAPH_H_INCLUDE

#include <iostream>
using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode {
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge {
    adrNode Node;
    adrEdge Next;
};

struct Graph {
    adrNode first;
};

void CreateGraph(Graph &G);
void InsertNode(Graph &G, infoGraph X);
void ConnectNode(adrNode N1, adrNode N2);
void PrintInfoGraph(Graph G);

// fungsi bantu: cari node berdasarkan info
adrNode FindNode(Graph G, infoGraph X);

// TAMBAHAN sesuai no 3
void PrintBFS(Graph G, adrNode N);

#endif
```

#### graph.cpp
```C++
#include "graph.h"

// Alokasi (fungsi bantu) 
static adrNode AllocateNode(infoGraph X) {
    adrNode P = new ElmNode;
    P->info = X;
    P->visited = 0;
    P->firstEdge = NULL;
    P->Next = NULL;
    return P;
}

static adrEdge AllocateEdge(adrNode N) {
    adrEdge E = new ElmEdge;
    E->Node = N;
    E->Next = NULL;
    return E;
}

// tambah edge di akhir list edge milik N
static void InsertLastEdge(adrNode N, adrNode Tujuan) {
    adrEdge E = AllocateEdge(Tujuan);
    if (N->firstEdge == NULL) {
        N->firstEdge = E;
    } else {
        adrEdge Q = N->firstEdge;
        while (Q->Next != NULL) {
            Q = Q->Next;
        }
        Q->Next = E;
    }
}

// ADT Graph 
void CreateGraph(Graph &G) {
    G.first = NULL;
}

// insert node di akhir list node
void InsertNode(Graph &G, infoGraph X) {
    adrNode P = AllocateNode(X);
    if (G.first == NULL) {
        G.first = P;
    } else {
        adrNode Q = G.first;
        while (Q->Next != NULL) {
            Q = Q->Next;
        }
        Q->Next = P;
    }
}

adrNode FindNode(Graph G, infoGraph X) {
    adrNode P = G.first;
    while (P != NULL) {
        if (P->info == X) {
            return P;
        }
        P = P->Next;
    }
    return NULL;
}

// graph tidak berarah: N1 -> N2 dan N2 -> N1
void ConnectNode(adrNode N1, adrNode N2) {
    if (N1 == NULL || N2 == NULL) {
        return;
    }
    InsertLastEdge(N1, N2);
    InsertLastEdge(N2, N1);
}

void PrintInfoGraph(Graph G) {
    adrNode P = G.first;
    while (P != NULL) {
        cout << P->info << " : ";
        adrEdge E = P->firstEdge;
        while (E != NULL) {
            cout << E->Node->info << " ";
            E = E->Next;
        }
        cout << endl;
        P = P->Next;
    }
}

//  TAMBAHAN sesuai no 3: BFS 

// set semua visited = 0 sebelum penelusuran
static void ResetVisited(Graph G) {
    adrNode P = G.first;
    while (P != NULL) {
        P->visited = 0;
        P = P->Next;
    }
}

// BFS pakai queue (array dinamis): kunjungi per level
void PrintBFS(Graph G, adrNode N) {
    if (N == NULL) {
        return;
    }
    ResetVisited(G);

    // hitung jumlah node untuk ukuran queue
    int jumlah = 0;
    adrNode P = G.first;
    while (P != NULL) {
        jumlah++;
        P = P->Next;
    }

    adrNode *Q = new adrNode[jumlah];
    int head = 0, tail = 0;

    N->visited = 1;          // tandai saat masuk queue agar tidak masuk dua kali
    Q[tail++] = N;           // enqueue

    while (head < tail) {
        adrNode X = Q[head++];   // dequeue
        cout << X->info << " ";
        adrEdge E = X->firstEdge;
        while (E != NULL) {
            if (E->Node->visited == 0) {
                E->Node->visited = 1;
                Q[tail++] = E->Node;
            }
            E = E->Next;
        }
    }
    cout << endl;
    delete[] Q;
}
```

#### main.cpp
```C++
#include "graph.h"

int main() {
    Graph G;
    CreateGraph(G);

    // node A sampai H (Gambar 14-14)
    for (char c = 'A'; c <= 'H'; c++) {
        InsertNode(G, c);
    }

    // edge (tidak berarah)
    ConnectNode(FindNode(G, 'A'), FindNode(G, 'B'));
    ConnectNode(FindNode(G, 'A'), FindNode(G, 'C'));
    ConnectNode(FindNode(G, 'B'), FindNode(G, 'D'));
    ConnectNode(FindNode(G, 'B'), FindNode(G, 'E'));
    ConnectNode(FindNode(G, 'C'), FindNode(G, 'F'));
    ConnectNode(FindNode(G, 'C'), FindNode(G, 'G'));
    ConnectNode(FindNode(G, 'D'), FindNode(G, 'H'));
    ConnectNode(FindNode(G, 'E'), FindNode(G, 'H'));
    ConnectNode(FindNode(G, 'F'), FindNode(G, 'H'));
    ConnectNode(FindNode(G, 'G'), FindNode(G, 'H'));

    PrintInfoGraph(G);

    // TAMBAHAN sesuai no 3
    cout << endl << "BFS dari A: ";
    PrintBFS(G, FindNode(G, 'A'));

    return 0;
}
```

### Output Unguided 3 :

![Screenshot Output Unguided](https://github.com/keizyakha/STRUKTUR-DATA/blob/main/MODUL14/Screenshot_Output_soal3.png)

penjelasan unguided 3

PrintBFS menelusuri graph dengan Breadth First Search, yaitu per level: node awal dulu, lalu semua tetangganya, lalu tetangga dari tetangganya. Untuk itu dipakai queue (antrian). Node awal dimasukkan ke antrian, lalu tiap kali ada node yang diambil dari depan antrian, node itu dicetak dan tetangganya yang belum dikunjungi dimasukkan ke belakang antrian. Node ditandai visited saat masuk antrian agar tidak masuk dua kali. Hasilnya A B C D E F G H.

## Kesimpulan

Dari praktikum ini, graph berhasil dibuat dengan multilist sehingga jumlah node dan edge-nya bisa bertambah atau berkurang. Graph yang dibuat tidak berarah, jadi setiap kali dua node dihubungkan, edge dibuat di kedua arah. Penelusuran dengan BFS dan DFS menghasilkan urutan yang berbeda dari node awal yang sama. BFS memakai queue dan mengunjungi node per level, sedangkan DFS memakai stack dan masuk sedalam mungkin dulu sebelum kembali. Penanda visited dipakai di keduanya agar tidak ada node yang dikunjungi dua kali. Hasil penelusuran juga dipengaruhi urutan edge, karena edge baru dipasang di depan list. Setelah node E dihapus, semua edge yang berhubungan dengannya ikut hilang dan penelusuran berjalan normal tanpa node tersebut.

## Referensi

[1] Laboratorium Informatika, Fakultas Informatika, Telkom University. Modul 14: Graph, Praktikum Struktur Data 102. Telkom University.

[2] Cormen, T.H., Leiserson, C.E., Rivest, R.L., & Stein, C. (2009). Introduction to Algorithms (3rd Edition), Chapter 22: Elementary Graph Algorithms. MIT Press.

[3] Cornell University. CS 2112 Lecture Notes: Graph Traversals. https://www.cs.cornell.edu/courses/cs2112/2019fa/lectures/traversals

[4] Ganapathi, P. Graphs, catatan kuliah algoritma, Stony Brook University. https://www3.cs.stonybrook.edu/~pramod.ganapathi/doc/algorithms/graphs.html
