<table class="table table-bordered table-striped table-condensed">
   <tr>
      <td>接口</td>
      <td>接口类别</td>
      <td>作用</td>
   </tr>
   <tr>
      <td>vector<T></td>
      <td>constructor</td>
      <td>默认构造函数，构造空的vector 对象</td>
   </tr>
   <tr>
      <td>vector(size_type count,const T& t)</td>
      <td>constructor</td>
      <td>构造函数</td>
   </tr>
   <tr>
      <td>vector(const vector&);</td>
      <td>constructor</td>
      <td>赋值构造函数，使用已存在vector<T> 类型对象构造一个新的副本</td>
   </tr>
   <tr>
      <td>size()</td>
      <td>Capacity</td>
      <td>获得vector 当前元素个数</td>
   </tr>
   <tr>
      <td>capacity()</td>
      <td>Capacity</td>
      <td>获取vector 已分配空间大小</td>
   </tr>
   <tr>
      <td>void reserver(unsigned long arg_capacity);</td>
      <td>Capacity</td>
      <td>设置vector 的capacity 大小</td>
   </tr>
   <tr>
      <td>void shrink_to_fit()</td>
      <td>Capacity</td>
      <td>释放未使用的capacity 空间</td>
   </tr>
   <tr>
      <td>bool empty()</td>
      <td>Capacity</td>
      <td>判断vector 是否为空</td>
   </tr>
   <tr>
      <td>max_size()</td>
      <td>Capacity</td>
      <td>给出vector<T> 理论上最大元素个数</td>
   </tr>
   <tr>
      <td>void push_back(const T& element_t);</td>
      <td>Modifiers</td>
      <td>添加一个元素到vector</td>
   </tr>
   <tr>
      <td>void pop_back()</td>
      <td>Modifiers</td>
      <td>Remove the last element of vector</td>
   </tr>
   <tr>
      <td>void clear()</td>
      <td>Modifiers</td>
      <td>Remove all element of vector. Implemented by calling pop_back()</td>
   </tr>
   <tr>
      <td>void resize(size_type count)</td>
      <td>Modifiers</td>
      <td>Resize the container to hold count elements ,use push_back & pop_back()  implement.</td>
   </tr>
   <tr>
      <td></td>
      <td></td>
      <td></td>
   </tr>
   <tr>
      <td>iterator erase(iterator& pos)</td>
      <td>Modifiers</td>
      <td>Erase element in pos position</td>
   </tr>
   <tr>
      <td>iterator& insert(iterator& pos, const T& value)</td>
      <td>Modifiers</td>
      <td>Insert element before pos </td>
   </tr>
   <tr>
      <td>const  T& front() const</td>
      <td>Element access</td>
      <td>Get first element</td>
   </tr>
   <tr>
      <td></td>
      <td></td>
      <td></td>
   </tr>
   <tr>
      <td>T& front()</td>
      <td>Element access</td>
      <td>Non const front()</td>
   </tr>
   <tr>
      <td></td>
      <td></td>
      <td></td>
   </tr>
   <tr>
      <td>const  T& back() const</td>
      <td>Element access</td>
      <td>Get last element</td>
   </tr>
   <tr>
      <td></td>
      <td></td>
      <td></td>
   </tr>
   <tr>
      <td>T& back()</td>
      <td>Element access</td>
      <td>Non const back()</td>
   </tr>
   <tr>
      <td></td>
      <td></td>
      <td></td>
   </tr>
   <tr>
      <td>const T& at(size_type pos) const</td>
      <td>Element access</td>
      <td>Get the pos element</td>
   </tr>
   <tr>
      <td></td>
      <td></td>
      <td></td>
   </tr>
   <tr>
      <td>T& at(size_type pos)</td>
      <td>Element access</td>
      <td>Non const at</td>
   </tr>
   <tr>
      <td></td>
      <td></td>
      <td></td>
   </tr>
   <tr>
      <td>const T& operator[] (size_type pos) const</td>
      <td>Element access</td>
      <td>Overloaded operator[]</td>
   </tr>
   <tr>
      <td></td>
      <td></td>
      <td></td>
   </tr>
   <tr>
      <td>const T& operator[] (size_type pos)</td>
      <td>Element access</td>
      <td>Non const overloaded operator[]</td>
   </tr>
   <tr>
      <td></td>
      <td></td>
      <td></td>
   </tr>
   <tr>
      <td>iterator& begin()</td>
      <td>Iterators</td>
      <td>Return iterator to the first element</td>
   </tr>
   <tr>
      <td>iterator& end()</td>
      <td>Iterators</td>
      <td>Return iterator to the  element following the last element</td>
   </tr>
   <tr>
      <td></td>
   </tr>
</table>