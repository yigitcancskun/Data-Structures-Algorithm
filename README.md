# Data Structures & Algorithms

<p align="left">
  <a href="https://github.com/yigitcancskun/Data-Structures-Algorithm"><img src="https://img.shields.io/badge/GitHub-yigitcancskun%2FData--Structures--Algorithm-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
</p>

<p align="center"><img src="assets/readme/giris.gif" width="840" alt="Gün ağarırken bir limanda 2, 1 ve 3 numaralı sandıklar sırayla dört yapıya giriyor. Stack onları üst üste diziyor, 3 en üstte kalıyor. Queue ve LinkedList 2, 1, 3 sırasıyla yan yana tutuyor. BinarySearchTree 2'yi köke, 1'i sola, 3'ü sağa koyuyor."></p>

Aynı üç sayıyı, 2, 1 ve 3'ü, bu sırayla dört yapıya veriyoruz; her biri onları kendi kuralına göre diziyor. Sayılar temsilîdir: `BST.py` bunları kullanıyor, diğer yapılara da karşılaştırabilmek için aynılarını verdik.

The same three numbers, 2, 1 and 3, go into four structures in that order, and each one arranges them by its own rule. The numbers come from `BST.py`; the other structures get the same ones for comparison.

Bu repo https://www.udemy.com/course/data-structures-algorithms-python/learn/lecture/26926214#overview kursundaki alıştırmaları ve ders içeriğini içermektedir.
ayrıca bir istatistik öğrencisi olduğumdan dolayı veri yapıları ve algoritmalar dersini alma şansım yok. ben de kendimi bu kısımda geliştiriyorum.

This repo contains above link's exercises and curriculum. Moreover i am a statistics student, the coding lectures are not too many. bcs of that im trying to improve and develop myself in that part.

## Stack, Queue, LinkedList

<p align="center"><img src="assets/readme/uclar.gif" width="840" alt="Aynı dolu yapılardan birer sayı çıkıyor. Stack'te pop() en üstteki 3'ü kaldırıyor. Queue'da dequeue() baştaki 2'yi siliyor ve 2 kayboluyor. LinkedList'te pop() baştan sona yürüyüp sondaki 3'ü koparıyor."></p>

Fark, bir sayı geri alınırken ortaya çıkıyor. `Stack.pop()` en üstteki 3'ü verir, `Queue.dequeue()` baştaki 2'yi siler (bu koddaki hâli onu geri döndürmez), `LinkedList.pop()` ise baştan sona yürüyüp sondaki 3'ü koparır.

The difference shows on the way out: the stack gives back 3, the queue removes 2 without returning it, and the linked list walks to its end to take off 3.

## BinarySearchTree

<p align="center"><img src="assets/readme/agac.gif" width="840" alt="İkili arama ağacına 2 kök olarak giriyor. 1, 2'den küçük olduğu için sola, 3 büyük olduğu için sağa iniyor. Sonra contains(3) kökten sağa giderek 3'ü buluyor ve True yanıyor."></p>

Ağaç yalnızca geliş sırasına değil, büyüklüğe de bakar: ilk gelen 2 kök olur, küçük olan sola, büyük olan sağa iner. Bir sayıyı ararken de aynı yolu izler.

The tree also compares values: smaller goes left, larger goes right, and a search follows the same path.

## Dosyalar / Files

| Dosya | İçinde ne var | What is inside |
| --- | --- | --- |
| [`Stack.py`](Stack.py) | Yığın: `push`, `pop` | Stack |
| [`Queue.py`](Queue.py) | Kuyruk: `enqueue`, `dequeue` | Queue |
| [`LinkedLists.py`](LinkedLists.py) | Tek yönlü bağlı liste | Singly linked list |
| [`DoublyLinkedList.py`](DoublyLinkedList.py) | Çift yönlü bağlı liste | Doubly linked list |
| [`BST.py`](BST.py) | İkili arama ağacı: `insert`, `contains` | Binary search tree |
| [`Heap.py`](Heap.py) | Max heap: `insert`, `remove` | Max heap |
| [`HashTables.py`](HashTables.py) | Hash tablosu ve bir mülakat sorusu | Hash table and an interview question |
| [`graphs.py`](graphs.py) | Komşuluk listesiyle graf | Graph with an adjacency list |
| [`sets.py`](sets.py) | Küme işlemleri | Set operations |
