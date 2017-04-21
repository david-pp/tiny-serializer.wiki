Welcome to the tiny-serializer wiki!

# 安装

```bash
mkdir build
cmake ../
make
make install
```

# 使用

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

