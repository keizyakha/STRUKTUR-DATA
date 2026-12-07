# <h1 align="center">Laporan Praktikum Modul 10 - TREE (BAGIAN PERTAMA) </h1>
<p align="center"> Keizya Khairunnisa - 109082500134</p>

## Dasar Teori

### 1. Rekursif

Rekursif adalah proses ketika sebuah fungsi atau prosedur memanggil dirinya sendiri. Fungsi rekursif harus punya kondisi khusus untuk menghentikan pemanggilan, serta bagian yang memanggil dirinya sendiri selama kondisi itu belum terpenuhi. Cara ini membuat kode lebih singkat dan mudah dipahami, tetapi butuh memori dan waktu proses yang lebih banyak [1].


### 2. Tree

Tree adalah struktur data non-linear yang tersusun dari node-node bertingkat. Node paling atas disebut root. Setiap node selain root punya tepat satu parent, dan node yang tidak punya anak disebut leaf. Kedalaman atau tinggi tree adalah jumlah node terbanyak pada satu cabang [1].

Sebuah tree memiliki karakteristik berikut [1]:

Tree yang tidak berisi node disebut empty tree.
Hanya ada satu node tanpa pendahulu, yaitu root.
Setiap node lainnya hanya memiliki satu pendahulu.


### 3. Binary Tree

Binary tree adalah tree yang setiap node-nya memiliki paling banyak dua anak, yaitu anak kiri dan anak kanan. Binary tree memiliki beberapa bentuk, di antaranya complete binary tree yang setiap levelnya terisi maksimum dengan pengecualian pada node terakhir, dan extended binary tree yang setiap node-nya memiliki tepat nol atau dua anak. Selain itu terdapat AVL tree, yaitu binary search tree yang selisih tinggi subtree kiri dan kanannya maksimal satu, serta heap tree yang mengatur urutan nilai antara induk dan anaknya [1].


### 4. Binary Search Tree

BST adalah binary tree yang datanya tersusun terurut. Semua nilai pada subtree kiri lebih kecil daripada induknya, sedangkan semua nilai pada subtree kanan lebih besar [1], [2]. Aturan ini membuat pencarian lebih terarah karena di setiap node cukup memilih satu arah. BST dapat diimplementasikan menggunakan linked list, dengan setiap node berisi data serta dua pointer yang menunjuk ke anak kiri dan anak kanan [1].


### 5. Operasi pada BST

Operasi dasar pada BST meliputi insert, update, search, dan delete. Pada proses insert, data baru dibandingkan mulai dari root, lalu diarahkan ke kiri jika lebih kecil atau ke kanan jika lebih besar sampai menemukan posisi kosong. Proses search menggunakan cara yang sama dan berhenti ketika data ditemukan atau pointer bernilai NULL. Sementara itu, jika update membuat posisi sebuah node melanggar aturan BST, tree harus disusun ulang [1].

Proses delete bergantung pada kondisi node yang dihapus. Node leaf bisa langsung dihapus, sedangkan node dengan satu anak digantikan oleh anaknya. Jika node memiliki dua anak, posisinya diganti dengan nilai terbesar dari subtree kiri atau nilai terkecil dari subtree kanan [1], [2]. Dalam BST, nilai terkecil berada pada node paling kiri (most-left) dan nilai terbesar pada node paling kanan (most-right) [1].


### 6. Traversal

Traversal adalah proses mengunjungi seluruh node pada tree dengan urutan tertentu, yang terdiri dari pre-order, in-order, dan post-order. Pre-order mengunjungi akar terlebih dahulu, kemudian subtree kiri dan kanan. In-order mengunjungi subtree kiri, akar, lalu subtree kanan, sehingga pada BST datanya tampil terurut dari yang terkecil. Adapun post-order mengunjungi subtree kiri dan kanan terlebih dahulu, kemudian akar paling akhir [1], [2].



## Guided 1 

#### rekursif.h
source code 
```C++
#ifndef REKURSIF_H
#define REKURSIF_H

// Deklarasi fungsi rekursif pangkat 2.
int pangkat_2(int x);

#endif // REKURSIF_H
```

#### rekursif.cpp
source code 
```C++  
#include "rekursif.h"

// Implementasi fungsi rekursif pangkat 2.
int pangkat_2(int x) {
    if (x == 0) {
        return 1;
    }

// Pemanggilan fungsi itu sendiri (rekursif case).
    else {
        return 2 * pangkat_2(x - 1);
    }   
}
```

#### main.cpp
source code 
```C++
#include <iostream>
#include "rekursif.h"

using namespace std;


int main() {
    int x;

    cout << "Menghitung pangkat 2 secara rekursif." << endl;
    cout << "Masukkan nilai x: ";
    cin >> x;

    if (x < 0) {
        cout << "Nilai x harus lebih besar atau sama dengan 0." << endl;
    } else {
        cout << " 2^" << x << " = " << pangkat_2(x) << endl;
    }

    return 0;
}
```

### Output guided 1 :

![Screenshot Output](https://github.com/keizyakha/STRUKTUR-DATA/blob/main/MODUL10/Screenshot_Output_Guided1.png)

penjelasan guided 1

Program ini menghitung nilai 2 pangkat x menggunakan fungsi rekursif, dan dibagi menjadi tiga file. File rekursif.h berisi deklarasi fungsi pangkat_2, rekursif.cpp berisi implementasinya, dan main.cpp mengatur input serta output.

Fungsi pangkat2 memiliki dua cabang. Jika argumen x adalah 0, maka fungsi langsung mengembalikan 1, sehingga pencabangan ini merupakan base case yang mengakhiri rekursi. Jika bukan 0, fungsi mengembalikan nilai 2 * pangkat2(x - 1), yang berarti fungsi ini memanggil dirinya sendiri dengan parameter dikurangi satu. Contohnya, jika x sama dengan 4, maka proses komputasi rekursi adalah 2 2 2 2 1, menghasilkan nilai 16.

Pada main.cpp, nilai x akan diminta dari pengguna, dan jika nilai x tersebut negatif, program akan menampilkan peringatan bahwa program akan berjalan terus tanpa henti karena rekursi tidak pernah mencapai 0.


## Guided 2 

#### bst.h
source code 
```C++
#ifndef BST_H
#define BST_H
#define Nil NULL

#include <iostream>
using namespace std;

typedef struct BST *node;

struct BST 
{
    int angka;
    node left, right;
};

typedef node BinTree;

bool isEmpty(BinTree tree);
void createTree(BinTree &tree);
node alokasi(int angka);
void dealokasi(node nodeHapus);

void insertNode(BinTree &tree, node nodeBaru);
void searchByData(BinTree tree, int angka);
void preOrder(BinTree tree);
void inOrder(BinTree tree); 
void postOrder(BinTree tree);

bool deleteNode(BinTree &tree, int angka);
node mostRight(BinTree tree);
node mostLeft(BinTree tree);
void deleteTree(BinTree &tree);
int size(BinTree tree);
int height(BinTree tree);
#endif
```

#### bst.cpp
source code 
```C++  
#include "bst.h"
#include <iostream>

using namespace std;
// NOTE : parameter tree disini maksudnya merujuk ke node; baik itu node root atau node lain dari tree

bool isEmpty(BinTree tree)
{
    if (tree == Nil)
    {
        return true;
    }
    else
    {
        return false;
    }
}

void createTree(BinTree &tree)
{
    tree = Nil;
}

node alokasi(int angkaInput)
{
    node nodeBaru = new BST;
    nodeBaru->angka = angkaInput;
    nodeBaru->left = Nil;
    nodeBaru->right = Nil;
    return nodeBaru;
}

void dealokasi(node nodeHapus)
{
    delete nodeHapus;
}

void insertNode(BinTree &tree, node nodeBaru)
{
    if (tree == Nil)
    {
        tree = nodeBaru;
        cout << "Node " << nodeBaru->angka << " berhasil ditambahkan ke dalam tree!" << endl;
        return;
    }
    else if (nodeBaru->angka < tree->angka)
    {
        insertNode(tree->left, nodeBaru);
    }
    else if (nodeBaru->angka > tree->angka)
    {
        insertNode(tree->right, nodeBaru);
    }
}

void searchByData(BinTree tree, int angkaCari)
{
    if (isEmpty(tree) == true)
    {
        cout << "Tree kosong!" << endl;
    }
    else
    {
        node nodeBantu = tree;
        node parent = Nil;
        bool ketemu = false;
        while (nodeBantu != Nil)
        {
            if (angkaCari < nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->left;
            }
            else if (angkaCari > nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->right;
            }
            else if (angkaCari == nodeBantu->angka)
            {
                ketemu = true;
                break;
            }
        }
        if (ketemu == false)
        {
            cout << "Data tidak ditemukan" << endl;
        }
        else if (ketemu == true)
        {
            cout << "Data ditemukan didalam tree!" << endl;
            cout << "Data Angka : " << nodeBantu->angka << endl;

            // menampilkan parentnya & pengecekan sibling
            node sibling = Nil;
            if (parent != Nil)
            {
                cout << "Parent : " << parent->angka << endl;
                if (parent->left == nodeBantu)
                {
                    sibling = parent->right;
                }
                else if (parent->right == nodeBantu)
                {
                    sibling = parent->left;
                }
            }
            else
            {
                cout << "Parent : - (node root)" << endl;
            }

            // menampilkan siblingnya
            if (sibling != Nil)
            {
                cout << "Sibling : " << sibling->angka << endl;
            }
            else
            {
                cout << "Sibling : - " << endl;
            }

            // menampilkan childnya
            if (nodeBantu->left != Nil)
            {
                cout << "Child kiri : " << nodeBantu->left->angka << endl;
            }
            else if (nodeBantu->left == Nil)
            {
                cout << "Child kiri : -" << endl;
            }
            if (nodeBantu->right != Nil)
            {
                cout << "Child kanan : " << nodeBantu->right->angka << endl;
            }
            else if (nodeBantu->right == Nil)
            {
                cout << "Child kanan : -" << endl;
            }
        }
    }
}

void preOrder(BinTree tree)
{ // tengah - kiri - kanan atau root - child kiri - child kanan
    if (tree == Nil)
    {
        return;
    }
    cout << tree->angka << " - ";
    preOrder(tree->left);
    preOrder(tree->right);
}

void inOrder(BinTree tree)
{ // kiri - tengah - kanan atau child kiri - root - child kanan
    if (tree == Nil)
    {
        return;
    }
    inOrder(tree->left);
    cout << tree->angka << " - ";
    inOrder(tree->right);
}

void postOrder(BinTree tree)
{ // kiri - kanan - tengah atau child kiri - child kanan - root
    if (tree == Nil)
    {
        return;
    }
    postOrder(tree->left);
    postOrder(tree->right);
    cout << tree->angka << " - ";
}

bool deleteNode(BinTree &tree, int angka)
{
    if (tree == Nil)
    {
        return false; // data tidak ditemukan di subtree ini
    }
    else
    {
        if (angka < tree->angka)
        {
            return deleteNode(tree->left, angka);
        }
        else if (angka > tree->angka)
        {
            return deleteNode(tree->right, angka);
        }
        else
        {
            // jika node yang mau dihapus ditemukan
            // Case 1 : node yang mau dihapus adalah leaf
            if (tree->left == Nil && tree->right == Nil)
            {
                node tmp = tree;
                tree = Nil;
                dealokasi(tmp);
            }
            // Case 2 : node yang mau dihapus hanya punya right child
            else if (tree->left == Nil)
            {
                node tmp = tree;
                tree = tree->right;
                dealokasi(tmp);
            }
            // Case 3 : node yang mau dihapus hanya punya left child
            else if (tree->right == Nil)
            {
                node tmp = tree;
                tree = tree->left;
                dealokasi(tmp);
            }
            // Case 4 : jika node yang mau dihapus punya dua child, maka ambil mostleft dari subtree kanan untuk menggantikan node yang mau dihapus
            else
            {
                // mostleft dari subtree kanan = node successor (node penerus)
                node successor = mostLeft(tree->right);
                // salin data successor ke node saat ini
                tree->angka = successor->angka;
                // hapus successor pada subtree kanan
                return deleteNode(tree->right, successor->angka);
            }
            return true; // berhasil dihapus
        }
    }
}

node mostRight(BinTree tree)
{
    while (tree->right != Nil)
    {
        tree = tree->right;
    }
    return tree;
}

node mostLeft(BinTree tree)
{
    while (tree->left != Nil)
    {
        tree = tree->left;
    }
    return tree;
}

void deleteTree(BinTree &tree)
{
    if (tree == Nil)
    {
        return;
    }
    else
    {
        deleteTree(tree->left);
        deleteTree(tree->right);
        dealokasi(tree);
        tree = Nil;
    }
}

int size(BinTree tree)
{ // mengembalikan jumlah semua node
    if (isEmpty(tree) == true)
    {
        return 0;
    }
    else
    {
        return 1 + size(tree->left) + size(tree->right);
    }
    cout << endl;
}

int height(BinTree tree)
{ // mengembalikan jumlah level tree
    if (isEmpty(tree) == true)
    {
        return -1; // tree kosong jika height = -1
    }
    else
    {
        int hl = height(tree->left);
        int hr = height(tree->right);
        int maxHeight;
        if (hl > hr)
        {
            maxHeight = hl;
        }
        else
        {
            maxHeight = hr;
        }
        return 1 + maxHeight;
    }
    cout << endl;
}
``` 

#### main.cpp
source code 
```C++
#include <iostream>
#include "bst.h"

using namespace std;

int main()
{
    BinTree tree;
    createTree(tree);

    int pilih, angka;

    do
    {
        cout << "========= MENU BST =========" << endl;
        cout << "1. Insert Node" << endl;
        cout << "2. Delete Node" << endl;
        cout << "3. Search Data" << endl;
        cout << "4. Tampilkan PreOrder" << endl;
        cout << "5. Tampilkan InOrder" << endl;
        cout << "6. Tampilkan PostOrder" << endl;
        cout << "7. Size Tree (jumlah node)" << endl;
        cout << "8. Height Tree (tinggi level)" << endl;
        cout << "9. Tampilkan mostright" << endl;
        cout << "10. Tampilkan mostleft" << endl;
        cout << "11. Delete Seluruh Tree" << endl;
        cout << "0. Keluar" << endl;
        cout << "pilihan anda : ";
        cin >> pilih;
        cout << endl;

        switch (pilih)
        {
        case 1:
            cout << "Masukkan angka: ";
            cin >> angka;
            insertNode(tree, alokasi(angka));
            cout << endl;
            break;

        case 2:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dihapus: ";
                cin >> angka;
                if (deleteNode(tree, angka))
                {
                    cout << "Data " << angka << " berhasil dihapus!" << endl;
                }
                else
                {
                    cout << "Data " << angka << " tidak ditemukan!" << endl;
                }
            }
            cout << endl;
            break;

        case 3:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dicari: ";
                cin >> angka;
                searchByData(tree, angka);
            }
            cout << endl;
            break;

        case 4:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PreOrder : ";
                preOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 5:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "InOrder : ";
                inOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 6:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PostOrder : ";
                postOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 7:
            cout << "Size Tree = " << size(tree) << endl;
            cout << endl;
            break;

        case 8:
            cout << "Height Tree = " << height(tree) << endl;
            cout << endl;
            break;

        case 9:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostright : " << mostRight(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 10:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostleft : " << mostLeft(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 11:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                deleteTree(tree);
                cout << "Seluruh tree berhasil dihapus!" << endl;
            }
            cout << endl;
            break;

        case 0:
            cout << "Keluar dari program..." << endl;
            break;

        default:
            cout << "Pilihan tidak valid!" << endl;
            break;
        }

    } while (pilih != 0);

    return 0;
}
```

### Output guided 2 :

![Screenshot Output](https://github.com/keizyakha/STRUKTUR-DATA/blob/main/MODUL10/Screenshot_Output_Guided2.png)

penjelasan guided 2

Program ini mengimplementasikan BST melalui linked list, terdapat tiga file, yaitu bst.h (struct node dan deklarasi), bst.cpp (definisi fungsi), dan main.cpp (menu). Pada tiap node, selain pointer menuju anak kiri dan kanan, juga terdapat sebuah angka. Saat insert, angka yang lebih kecil akan ditempatkan ke arah anak kiri dan yang lebih besar ke kanan.

Dengan menu yang tersedia, user bisa melakukan insert data baru, mencari data, menghapus data, serta menampilkan BST dalam pre-order, in-order, dan post-order. Ketika mencari suatu data, parent, sibling, dan children juga akan ditampilkan. Penghapusan data menyesuaikan dengan jumlah anak dari node target. Jika anaknya dua, node akan diganti dengan nilai terkecil pada subtree kanan.

Program juga bisa menghitung banyaknya node, tinggi pohon, mencari nilai terbesar (most-right) dan terkecil (most-left), serta mengosongkan seluruh tree. Menu terus berulang hingga user memasukkan angka 0.


## Unguided 

### 1. Buatlah ADT Binary Search Tree menggunakan Linked list sebagai berikut di dalam file "bstree.h":
```text
Type infotype: integer
Type address : pointer to Node
Type Node: <
    info : infotype
    left, right : address
>
function alokasi( x : infotype ) → address
procedure insertNode( input/output root : address, input x : infotype )
function findNode( x : infotype, root : address ) → address
procedure printInorder( input root : address )
```
Buatlah implementasi ADT Binary Search Tree pada file "bstree.cpp" dan cobalah hasil implementasi ADT pada file "main.cpp".

source code unguided soal 1
#### bstree.h
```C++
#ifndef BSTREE_H
#define BSTREE_H
#include <cstddef>
#define Nil NULL

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left, right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);

#endif
```

#### bstree.cpp
```C++
#include <iostream>
#include "bstree.h"
using namespace std;

address alokasi(infotype x) {
    address p = new Node;
    p->info = x;
    p->left = Nil;
    p->right = Nil;
    return p;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else if (x < root->info) {
        insertNode(root->left, x);
    } else if (x > root->info) {
        insertNode(root->right, x);
    }
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) {
        return root;
    } else if (x < root->info) {
        return findNode(x, root->left);
    } else {
        return findNode(x, root->right);
    }
}

void printInorder(address root) {
    if (root != Nil) {
        printInorder(root->left);
        cout << root->info << " - ";
        printInorder(root->right);
    }
}
```
#### main.cpp
```C++
#include <iostream>
#include "bstree.h"
using namespace std;

int main() {
    cout << "Hello World" << endl;
    address root = Nil;
    insertNode(root, 1);
    insertNode(root, 2);
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 5);
    insertNode(root, 3);
    insertNode(root, 6);
    insertNode(root, 7);
    printInorder(root);
    return 0;
}
```

### Output Unguided soal 1 :

![Screenshot Output Unguided](https://github.com/keizyakha/STRUKTUR-DATA/blob/main/MODUL10/Screenshot_Output_soal1.png)


penjelasan unguided 1

Program membuat BST menggunakan linked list di mana tiap node terdiri dari data dan pointer ke anak kiri serta kanan. Fungsi allocNode mengalokasikan node baru, insertNode menaruh data dengan aturan nilai yang lebih kecil di anak kiri dan yang lebih besar di anak kanan, findNode mencari sebuah data dalam BST, dan printInorder mencetak isi tree secara sorted order. Ada dua kali insert angka 6, tapi hanya satu yang masuk ke BST, sehingga outputnya adalah 1 - 2 - 3 - 4 - 5 - 6 - 7.


### 2. Buatlah fungsi untuk menghitung jumlah node dengan fungsi berikut.
```Text
fungsi hitungJumlahNode( root:address ) : integer
/* fungsi mengembalikan integer banyak node yang ada di dalam BST */
fungsi hitungTotalInfo( root:address, start:integer ) : integer
/* fungsi mengembalikan jumlah (total) info dari node-node yang ada di dalam BST */
fungsi hitungKedalaman( root:address, start:integer ) : integer
/* fungsi rekursif mengembalikan integer kedalaman maksimal dari binary tree */
```

source code unguided 2
#### bstree.h
```C++
#ifndef BSTREE_H
#define BSTREE_H
#include <cstddef>
#define Nil NULL

// ===== SAMA DENGAN SOAL 1 =====
typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left, right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);

// ===== BARU DI SOAL 2 =====
int hitungJumlahNode(address root);
int hitungTotalInfo(address root, int start);
int hitungKedalaman(address root, int start);

#endif
```

#### bstree.cpp
```C++
#include <iostream>
#include "bstree.h"
using namespace std;

// ===== SAMA DENGAN SOAL 1 =====

// membuat node baru
address alokasi(infotype x) {
    address p = new Node;
    p->info = x;
    p->left = Nil;
    p->right = Nil;
    return p;
}

// memasukkan data: kecil ke kiri, besar ke kanan
void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else if (x < root->info) {
        insertNode(root->left, x);
    } else if (x > root->info) {
        insertNode(root->right, x);
    }
}

// mencari node berdasarkan nilai
address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) {
        return root;
    } else if (x < root->info) {
        return findNode(x, root->left);
    } else {
        return findNode(x, root->right);
    }
}

// menampilkan data: kiri, akar, kanan
void printInorder(address root) {
    if (root != Nil) {
        printInorder(root->left);
        cout << root->info << " - ";
        printInorder(root->right);
    }
}

// ===== menambahkan kode baru sesuai soal 2 =====

// menghitung banyak node
int hitungJumlahNode(address root) {
    if (root == Nil) {
        return 0;
    }
    return 1 + hitungJumlahNode(root->left) + hitungJumlahNode(root->right);
}

// menjumlahkan isi semua node
int hitungTotalInfo(address root, int start) {
    if (root == Nil) {
        return start;
    }
    start = start + root->info;
    start = hitungTotalInfo(root->left, start);
    return hitungTotalInfo(root->right, start);
}

// mencari kedalaman maksimal tree
int hitungKedalaman(address root, int start) {
    if (root == Nil) {
        return start;
    }
    int kiri = hitungKedalaman(root->left, start + 1);
    int kanan = hitungKedalaman(root->right, start + 1);
    return (kiri > kanan) ? kiri : kanan;
}
```

#### main.cpp
```C++
#include <iostream>
#include "bstree.h"
using namespace std;

int main() {
    // ===== SAMA DENGAN SOAL 1 =====
    cout << "Hello World" << endl;
    address root = Nil;
    insertNode(root, 1);
    insertNode(root, 2);
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 5);
    insertNode(root, 3);
    insertNode(root, 6);
    insertNode(root, 7);
    printInorder(root);

    // ===== menambahkan kode baru sesuai soal 2 =====
    cout << "\n";
    cout << "kedalaman : " << hitungKedalaman(root, 0) << endl;
    cout << "jumlah node : " << hitungJumlahNode(root) << endl;
    cout << "total : " << hitungTotalInfo(root, 0) << endl;

    return 0;
}
```

### Output Unguided 2 :

![Screenshot Output Unguided](https://github.com/keizyakha/STRUKTUR-DATA/blob/main/MODUL10/Screenshot_Output_soal2.png)

penjelasan unguided 2

Soal 2 memakai program tree dari soal 1, ditambah tiga fungsi rekursif. Fungsi hitungJumlahNode menghitung banyaknya node, yaitu node itu sendiri ditambah node di kiri dan kanannya, sehingga hasilnya 7. Fungsi hitungTotalInfo menjumlahkan angka di semua node (1 sampai 7), hasilnya 28. Fungsi hitungKedalaman mencari jalur terpanjang dari akar ke bawah, yaitu 1 → 2 → 6 → 4 → 3, sehingga kedalamannya 5.

## 3. Print tree secara pre-order dan post-order.

source code unguided 3
#### bstree.h
```C++
#ifndef BSTREE_H
#define BSTREE_H
#include <cstddef>
#define Nil NULL

// ===== SAMA DENGAN SOAL 1 =====
typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left, right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);

// ===== BARU DI SOAL 3 =====
void printPreorder(address root);
void printPostorder(address root);

#endif
```

#### bstree.cpp
```C++
#include <iostream>
#include "bstree.h"
using namespace std;

// ===== SAMA DENGAN SOAL 1 =====

// membuat node baru
address alokasi(infotype x) {
    address p = new Node;
    p->info = x;
    p->left = Nil;
    p->right = Nil;
    return p;
}

// memasukkan data: kecil ke kiri, besar ke kanan
void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else if (x < root->info) {
        insertNode(root->left, x);
    } else if (x > root->info) {
        insertNode(root->right, x);
    }
}

// mencari node berdasarkan nilai
address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) {
        return root;
    } else if (x < root->info) {
        return findNode(x, root->left);
    } else {
        return findNode(x, root->right);
    }
}

// menampilkan data: kiri, akar, kanan
void printInorder(address root) {
    if (root != Nil) {
        printInorder(root->left);
        cout << root->info << " - ";
        printInorder(root->right);
    }
}

// ===== BARU DI SOAL 3 =====

// menampilkan data: akar, kiri, kanan
void printPreorder(address root) {
    if (root != Nil) {
        cout << root->info << " - ";
        printPreorder(root->left);
        printPreorder(root->right);
    }
}

// menampilkan data: kiri, kanan, akar
void printPostorder(address root) {
    if (root != Nil) {
        printPostorder(root->left);
        printPostorder(root->right);
        cout << root->info << " - ";
    }
}
```

#### main.cpp
```C++
#include <iostream>
#include "bstree.h"
using namespace std;

int main() {
    // ===== BARU DI SOAL 3 =====
    // data disusun sesuai Gambar 10-18
    address root = Nil;
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 7);
    insertNode(root, 2);
    insertNode(root, 5);
    insertNode(root, 1);
    insertNode(root, 3);

    cout << "Pre-order  : ";
    printPreorder(root);
    cout << "\nPost-order : ";
    printPostorder(root);
    cout << endl;

    return 0;
}
```

### Output Unguided 3 :

![Screenshot Output Unguided](https://github.com/keizyakha/STRUKTUR-DATA/blob/main/MODUL10/Screenshot_Output_soal3.png)

penjelasan unguided 3

Soal 3 menampilkan isi tree pada Gambar 10-18 dengan dua cara traversal. Agar bentuknya sama dengan gambar, angka dimasukkan dengan urutan 6, 4, 7, 2, 5, 1, 3, sehingga 6 menjadi akar, angka yang lebih kecil berada di kiri, dan yang lebih besar di kanan.

Fungsi printPreorder mencetak akar lebih dulu, kemudian seluruh cabang kiri, baru cabang kanan. Jadi 6 tampil pertama, disusul cabang kiri (4, 2, 1, 3, 5), lalu 7. Hasilnya 6 - 4 - 2 - 1 - 3 - 5 - 7.

Fungsi printPostorder kebalikannya dalam hal posisi akar, yaitu cabang kiri dan kanan dicetak dulu, baru akarnya. Karena itu 1 dan 3 tampil sebelum 2, dan 6 muncul paling akhir. Hasilnya 1 - 3 - 2 - 5 - 4 - 7 - 6.


## Kesimpulan

Berdasarkan praktikum Modul 10, dapat disimpulkan bahwa rekursif merupakan sebuah teknik di mana sebuah fungsi memanggil dirinya sendiri secara terus-menerus hingga kondisi base case tercapai. Teknik ini dapat membuat kode menjadi lebih singkat dan sangat sesuai digunakan untuk tree, karena setiap pohon di dalamnya juga merupakan sebuah tree.

Binary Search Tree (BST) adalah tree yang menyimpan data sehingga nilai node pada subtree di sebelah kiri selalu lebih kecil daripada nilai node induk, sedangkan nilai node pada subtree di sebelah kanan selalu lebih besar daripada nilai node induk. Dengan aturan tersebut, pencarian data menjadi lebih efisien. Dalam praktik dan latihan, BST diimplementasikan menggunakan linked list sehingga mencakup fungsi insert data, search data, delete data, serta fungsi tambahan seperti count nodes, sum nodes, dan tree depth.

Data dalam tree juga bisa di-traverse dengan pre-order, in-order, dan post-order. Ketiga cara ini mengakses node yang sama namun dengan urutan yang berbeda, dan hanya in-order yang menghasilkan data dalam BST menjadi terurut.


## Referensi

[1] Fakultas Informatika, "Modul 10: Tree (Bagian Pertama)," dalam Modul Praktikum Struktur Data. Bandung: Universitas Telkom.

[2] T. H. Cormen, C. E. Leiserson, R. L. Rivest, dan C. Stein, Introduction to Algorithms, 4th ed. Cambridge, MA: MIT Press, 2022.