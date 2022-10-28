**向量**（Vector）是一个封装了动态大小数组的顺序容器（Sequence Container）。跟任意其它类型容器一样，它能够存放各种类型的对象。可以简单的认为，向量是一个能够存放任意类型的动态数组。  
**容器特性**：1）**顺序序列**，顺序容器中的元素按照严格的线性顺序排序。可以通过元素在序列中的位置访问对应的元素；2）**动态数组**，支持对序列中的任意元素进行快速直接访问，甚至可以通过指针算述进行该操作，提供了在序列末尾相对快速地添加/删除元素的操作；3）**能够感知内存分配器**，容器使用一个内存分配器对象来动态地处理它的存储需求。  
**1.构造函数**  
参考[C++ API文档](https://en.cppreference.com/w/cpp/container/vector)，std::vector构造函数共有10个，如下所示：  
1）**默认构造函数**。构造拥有默认构造的分配器的空容器，**复杂度**为常数。  
<html>
<body style="text-align: left;">
<!--StartFragment-->

vector(); | (C++17 前)
:-- | :--
vector() noexcept(noexcept(Allocator())); | (C++17 起)(C++20 前)
constexpr vector() noexcept(noexcept(Allocator())); | (C++20 起)

<!--EndFragment-->
</body>
</html>  
2）构造拥有给定分配器alloc的空容器，复杂度为常数。  
<html>
<body>
<!--StartFragment-->

explicit vector( const Allocator& alloc ); | (C++17 前)
:-- | :--
explicit vector( const Allocator& alloc ) noexcept; | (C++17 起)(C++20 前)
constexpr explicit vector( const Allocator& alloc ) noexcept; | (C++20 起)

<!--EndFragment-->
</body>
</html>
3）构造拥有count个有值value的元素的容器，复杂度与count成线性。  
<html>
<body>
<!--StartFragment-->

explicit vector(size_type count, const T& value = T(), const Allocator& alloc = Allocator()); | (C++11 前)
:-- | :--
vector(size_type count, const T& value, const Allocator& alloc = Allocator()); | (C++11 起)(C++20 前)
constexpr vector(size_type count, const T& value, const Allocator& alloc = Allocator()); | (C++20 起)

<!--EndFragment-->
</body>
</html>
4）构造拥有个count默认插入的T实例的容器。不进行复制，复杂度与count成线性。  
<html>
<body>
<!--StartFragment-->

explicit vector(size_type count); | (C++11 起)(C++14 前)
:-- | :--
explicit vector(size_type count, const Allocator& alloc = Allocator()); | (C++14 起)(C++20 前)
constexpr explicit vector(size_type count, const Allocator& alloc = Allocator()); | (C++20 起)

<!--EndFragment-->
</body>
</html>
5）构造拥有范围[first, last)内容的容器，复杂度与first和last的距离成线性。  
<html>
<body>
<!--StartFragment-->

template<class InputIt>vector(InputIt first, InputIt last, const Allocator& alloc = Allocator()); | (C++20 前)
:-- | :--
template<class InputIt>constexpr vector(InputIt first, InputIt last, const Allocator& alloc = Allocator()); | (C++20 起)

<!--EndFragment-->
</body>
</html>
6）复制构造函数。构造拥有other内容的容器，如同通过调用std::allocator_traits<allocator_type>::select_on_container_copy_construction(other.get_allocator())获得分配器，复杂度与other的大小成线性。  
<html>
<body>
<!--StartFragment-->

vector(const vector& other); | (C++20 前)
:-- | :--
constexpr vector(const vector& other); | (C++20 起)

<!--EndFragment-->
</body>
</html>
7）构造拥有other内容的容器，以alloc为分配器，复杂度与other的大小成线性。  
<html>
<body>
<!--StartFragment-->

vector( const vector& other, const Allocator& alloc ); | (C++11 起)(C++20 前)
:-- | :--
constexpr vector( const vector& other, const Allocator& alloc ); | (C++20 起)

<!--EndFragment-->
</body>
</html>
8）移动构造函数。用移动语义构造拥有other内容的容器。分配器通过属于other的分配器移动构造获得。移动后，保证other为empty()，复杂度为常数。  
<html>
<body>
<!--StartFragment-->

vector( vector&& other ); | (C++11 起)(C++17 前)
:-- | :--
vector( vector&& other ) noexcept; | (C++17 起)(C++20 前)
constexpr vector( vector&& other ) noexcept; | (C++20 起)

<!--EndFragment-->
</body>
</html>
9）有分配器扩展的移动构造函数。以alloc为新容器的分配器，从other移动内容；若alloc != other.get_allocator()，则它导致逐元素移动。（该情况下，移动后不保证other为空），若alloc != other.get_allocator()则复杂度为线性，否则为常数。  
<html>
<body>
<!--StartFragment-->

vector( vector&& other, const Allocator& alloc ); | (C++11 起)(C++20 前)
:-- | :--
constexpr vector( vector&& other, const Allocator& alloc ); | (C++20 起)

<!--EndFragment-->
</body>
</html>
10）构造拥有initializer_list init内容的容器，复杂度与init的大小成线性。  
<html>
<body>
<!--StartFragment-->

vector( std::initializer_list<T> init, const Allocator& alloc = Allocator() ); | (C++11 起)(C++20 前)
:-- | :--
constexpr vector( std::initializer_list<T> init, const Allocator& alloc = Allocator() ); | (C++20 起)

<!--EndFragment-->
</body>
</html>

**2.析构函数**  
<html>
<body>
<!--StartFragment-->

~vector(); | (C++20 前)
:-- | :--
constexpr ~vector(); | (C++20 起)

<!--EndFragment-->
</body>
</html>
销毁vector。调用元素的析构函数，然后解分配所用的存储。注意，若元素是指针，则不销毁所指向的对象，复杂度与vector大小成线性。  













