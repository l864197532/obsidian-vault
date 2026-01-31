~~~java
private static final long serialVersionUID = 6214790243416807050L;  
  
jdk.internal.misc.Unsafe U = jdk.internal.misc.Unsafe.getUnsafe();  
拿到一个Unsafe类的静态对象，Unsafe 类提供 CAS 底层操作

private static final long VALUE = U.objectFieldOffset(AtomicInteger.class, "value");  
 value 的内存偏移量（用于 CAS 操作）
  
private volatile int value;
​**​`volatile`保证可见性** - `get()`总是能读到最新值。- `set()`写入后对其他线程立即可见。

使用unsafe类配合offect 来进行直接读取内存的数据。







~~~
