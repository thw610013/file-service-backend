# 图片存储服务

## 项目作用

这是一个基于Spring Boot开发的图片存储服务，主要用于接收客户端上传的图片文件，对图片进行压缩处理后存储在服务器指定目录。

主要功能：
- 接收图片上传请求
- 自动压缩图片以节省存储空间
- 按日期分类存储图片文件
- 提供图片访问URL供外部调用
- 支持自定义存储路径和访问域名

> **注意**：根据您的部署架构，图片访问是由Nginx直接提供服务的，而不是由本Java应用提供。本服务仅负责图片存储和生成访问URL，这样的架构可以获得更好的性能。

## 实现方法

### 技术栈
- Spring Boot 3.5.5
- Java 21
- Hutool工具库（图片处理）
- Maven构建工具

### 核心功能实现

1. **图片上传接口** (`PictureController.java`)
   - 接收MultipartFile类型的文件上传
   - 对上传的图片进行压缩处理（使用Hutool的ImgUtil工具）
   - 按照日期创建子目录进行文件分类存储
   - 使用UUID生成唯一文件名避免冲突
   - 返回可访问的图片URL

2. **静态资源配置** (`StaticResourceConfig.java`)
   - 配置静态资源映射，将[/files/**]路径映射到本地文件系统
   - 确保应用启动时上传目录存在
   - 支持自定义上传目录路径

3. **Docker容器化部署** (`Dockerfile`)
   - 基于azul/zulu-openjdk:21镜像
   - 设置时区为东八区
   - 安装常用工具(vim, curl)
   - 创建上传目录
   - 暴露8999端口

## 启动时需要注意的环境变量

### 必要环境变量

1. **file.upload.dir**
   - 说明：图片存储的本地目录路径
   - 默认值：`${user.home}/uploads/` (用户主目录下的uploads文件夹)
   - 示例：`/app/uploads/` 或 `/data/images/`
   - 注意：需要确保运行应用的用户对该目录有读写权限

2. **file.access.url**
   - 说明：访问图片文件时的URL前缀
   - 默认值：`http://localhost:8999/files/`
   - 示例：如果部署在公网服务器上，应该设置为 `http://your-domain.com/files/`
   - 注意：该URL需要与实际部署的域名和端口匹配

### Docker部署示例

构建镜像：
```bash
# 构建Docker镜像
docker build -t file-service:latest .
```

运行容器：

url 只是示例，请替换成自己的服务器地址
```bash
docker run -d -p 8999:8999 \
-v ~/uploads:/root/uploads \
-e FILE_ACCESS_URL="https://10.8.9.31/files/" \
--name file-service \
file-service:latest
```

### 使用方式
返回的URL格式类似于：`http://localhost:8999/files/2025-10-14/uuid_filename.jpg`

### 目录结构
```
uploads/
└── 2025-10-14/
    ├── uuid1_filename.jpg
    └── uuid2_filename.jpg
```

