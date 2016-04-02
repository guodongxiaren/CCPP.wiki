Effective STL

|条款|标记|标题
|----|----|---
|2|重点|不要试图编写独立于容器类型的代码
|7|重点|若容器中包含**new** 创建的指针，切记在容器析构前将其**delete** 掉
|**9**|难点|慎重选择删除元素的方法<kbd>妙</kbd>
|**10**|难点|了解分配子（allocator）的约定和限制
|**11**|难点|理解自定义分配子的合理用法
|13|重点|**vector** 和 **string** 优先于动态分配数组
|15|重点|注意 **string** 实现的多样性
|17|重点|使用**swap技巧** 除去多余的容量
|**19**|难点|理解相等（equality）和等价（equivalence）的区别
|21|重点|总是让比较函数在等值的情况下返回**false**
|22|重点|切勿直接修改 **set** 或 **multiset** 中的键
|23|重点|考虑使用 **vector** 替代关联容器
|24|重点|当效率至关重要时，在 **map::operator[]** 与 **map::insert** 之间做出选择
|26|重点|**iterator**优先于**const_iterator**、**reverse_iterator**及**const_reverse_iterator**
|**29**|难点|对于逐个字符的输入请考虑使用 **istreambuf_iterator**（空白符）
|30|重点|确保目标区间足够大（提到**transform**）
|31|重点|了解各种与排序有关的选择（**partition**、**nth_element**...）
|32|重点|若确实需要删除元素，请在 **remove** 这类算法之后调用 **erase**
|33|重点|对包含指针的容器使用 **remove** 这一类算法时要特别小心
|**35**|难点|**mismatch**或**lexicographical_compare**实现简单忽略大小写的字符串比较
|36|重点|理解 **copy_if** 算法的正确实现（C++11 已引入）
|37|重点|使用 **accumulate** 或者 **for_each** 进行区间统计
|38|重点|遵循按值传递的原则来设计函数子类（提到**桥接**和**Pimpl**）
|**39**|难点|确保判别式是“纯函数”（**remove_copy_if**）
|**40**|难点|若一个类是函数函数子，则应使它可配接
|**41**|难点|理解 ptr_fun、mem_fun 和 mem_fun_ref 的来由（C++11 有新概念）
|45|重点|正确区分count、find、binary_search、lower_bound、upper_bound 和 equal_range
|46|重点|考虑使用函数对象而不是函数作为 STL 算法的参数