## 检查当前 Swap 状态

```bash
sudo swapon --show
# 或者
free -h
```

## 新建swap 内存交换分区

- 可选工具 `GParted`

**假设你有一个空闲分区 /dev/sdb2**

### 格式化分区

```sh
sudo mkswap /dev/sdb2
```

### 启用

```sh
sudo swapon /dev/sdb2
sudo swapon --show
```

### 获取UUID

```sh
sudo blkid /dev/sdb2
```

### 写入 fstab

#### 编辑：

```sh
sudo nano /etc/fstab
```

#### 写入:

```ini
UUID=12345678-xxxx-xxxx-xxxx-123456789abc none swap sw 0 0
```

#### 测试：

```sh
sudo mount -a
```

---

## 创建 Swap 文件

```bash
# 创建 2GB 的 swapfile 文件
sudo dd if=/dev/zero of=/swapfile bs=1M count=4096
# sudo fallocate -l 4G /swapfile
```

## 设置 Swap 文件权限

```bash
sudo chmod 600 /swapfile
```

## 启用 Swap 文件

```bash
# 格式化
sudo mkswap /swapfile
# 激活 Swap
sudo swapon /swapfile
```

## 配置开机自动挂载

1. 编辑 `/etc/fstab` 文件，添加以下内容：

```bash
/swapfile none swap sw 0 0
```

2. 命令行

```bash
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

---

## 关闭 Swap

```bash
sudo swapoff /swapfile
sudo sed -i '/swapfile/d' /etc/fstab
sudo rm -f /swapfile
```

---

## 调整 Swap 使用倾向（可选）

### 查看当前值：

```sh
cat /proc/sys/vm/swappiness
```

- 通常默认 `60`.

### 如果内存较大（16GB+），可改为：

```sh
sudo sysctl vm.swappiness=10
```

### 永久生效：

```sh
sudo nano /etc/sysctl.conf
```

#### 添加：

```ini
vm.swappiness=10
```

#### 应用：

```sh
sudo sysctl -p
```
