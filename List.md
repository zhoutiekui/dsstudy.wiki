# List
## List的模板类定义
  首先是ListNode类，然后才是List类。ListNode类定义了数据节点Struct,List定义了数据结构。  
```
template <typename T>
struct ListNode{  
T data;  
ListNode<T> * pred;  
ListNode<T> * succ;   

// 构造函数
ListNode(){}
ListNode(T &e,ListNode<T> * p = NULL, ListNode<T> * s = NULL):data(e),pred(p),succ(s) {}

//操作接口
ListNode<T> * insertAsPred(T const&e){};
ListNode<T> * insertAsSucc(T const&e){};
}  
```

## 由秩到位置的转换
主要重载了[]操作符
如果是List[r],则做r次p=p->succ操作，从头向后做r次扫描操作
template <typename T>