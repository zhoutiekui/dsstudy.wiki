# List
## List的模板类定义
  首先是ListNode类，然后才是List类。ListNode类定义了数据节点Struct,List定义了数据结构。  
  template &lttypename T&gt
  struct ListNode{  
  T data;  
  ListNode<T> * pred;  
  ListNode<T> * succ;   
  }  


## 由秩到位置的转换
主要重载了[]操作符
如果是List[r],则做r次p=p->succ操作，从头向后做r次扫描操作
template <typename T>