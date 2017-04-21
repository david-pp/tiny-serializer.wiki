Welcome to the tiny-serializer wiki!

# 安装

```bash
mkdir build
cmake ../
make
make install
```

# 编译

示例文件`a.cpp`

```c++
#include <tinyworld/tinyserializer.h>
#include <tinyworld/tinyserializer_proto.h>

int main()
{
	uint32_t v1 = 1024;
	std::string data = serialize(v1);

	uint64_t v2 = 0;
	deserialize(v2, data);

	std::cout << v2 << std::endl;
}
```

- 方式1：

```bash
 g++ -std=c++11 -o a a.cpp -L/usr/local/lib -ltinyserializer -lprotobuf
```

- 方式2：

```bash
g++ -std=c++11 -o a a.cpp /usr/local/include/tinyworld/archive.pb.cc -L/usr/local/lib -lprotobuf
```
