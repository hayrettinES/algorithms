<div align="center">

# 🌳 algorithms

**Classic data structures and graph algorithms written from scratch in C#.**
Five interactive console programs in one solution.

![C#](https://img.shields.io/badge/C%23-.NET_10-0c0702?style=for-the-badge&logo=dotnet&logoColor=ffb000)
![no libraries](https://img.shields.io/badge/dependencies-zero-ffb000?style=for-the-badge&logoColor=0c0702)

</div>

```text
algorithms/
├── AvlTree/              self-balancing binary search tree
├── BankQueue/            priority queue on a linked list (bank line)
├── Bfs/                  breadth-first search on an adjacency matrix
├── Dfs/                  depth-first search on an adjacency matrix
├── CircularLinkedList/   circular singly linked list
└── algorithms.sln
```

## 📚 What's inside
| project | idea | operations | complexity |
|---|---|---|---|
| **AvlTree** | BST that keeps itself balanced with LL / RR / LR / RL rotations | insert · delete · search · print | O(log n) each |
| **BankQueue** | customers wait by priority: pregnant → elderly → regular | enqueue by priority · serve next · show line | insert O(n) · serve O(1) |
| **Bfs** | visits the graph level by level using a queue | build matrix · traverse from any node | O(V²) |
| **Dfs** | goes as deep as possible, then backtracks | build matrix · traverse from any node | O(V²) |
| **CircularLinkedList** | the tail points back to the head, and only `tail` is stored | add front / back / at index · remove front / back / at index | O(1) ends · O(n) middle |

## 🚀 Run
```bash
dotnet run --project AvlTree
dotnet run --project BankQueue
dotnet run --project Bfs
dotnet run --project Dfs
dotnet run --project CircularLinkedList
```
You need the **.NET 10 SDK**. Each program is a menu in the terminal, with prompts in Turkish.

### Example: BFS vs DFS on the same graph
```text
nodes: 4      edges: 0–1, 0–2, 1–3, 2–3

BFS Traversal:  0 1 2 3
DFS Traversal:  0 1 3 2
```

<div align="center"><sub>part of <a href="https://github.com/hayrettinES">hayrettinOS</a></sub></div>
