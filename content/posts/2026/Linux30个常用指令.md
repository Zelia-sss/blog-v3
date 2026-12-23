---
title: Linux指令
description: 常用的linux指令
date: 2026-12-23 11:27:25
updated: 2026-12-23 11:27:25
image: https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/960c76de33b5e6713d82fdb878ad6179.jpg
categories: [study]
tags: [Linux,study]
---

---

## 常用的Linux指令

下边的所有指令我都是在WSL里头敲的

```
pwd #查看当前在哪个目录
```

![image-20261222162749614](https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/image-20261222162749614.png)

```
ls  #列出当前目录文件
ls -a  #列出全部文件(包含隐藏文件)
```

![image-20261222163127582](https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/image-20261222163127582.png)

```
mkdir test # 新建文件夹 mkdir 文件夹名称
ls #查看一下刚刚建的文件夹建好了吗

touch test.txt #新建文件
ls #查看一下刚刚建的文件建好了吗
```

![image-20261222163517333](https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/image-20261222163517333.png)

![image-20261222163624718](https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/image-20261222163624718.png)

```
cd ~ #切换到家目录，cd是切换目录
```

![image-20261222161312264](https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/image-20261222161312264.png)

```
echo "hello">test.txt   #向test.txt中写入内容,>是覆盖，>>是追加
cat test.txt #查看刚才写入的内容是否真的写入了
```

![image-20261222161548391](https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/image-20261222161548391.png)

```
whoami #查看当前用户名
```

![image-20261222161752034](https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/image-20261222161752034.png)

### 关于mv究竟是改名还是移动？

mv 源文件 目标  

| 命令                        | 目标长什么样                   | mv 的理解                       | 效果                  |
| --------------------------- | ------------------------------ | ------------------------------- | --------------------- |
| mv test.txt test/           | test/ 是已存在目录             | 搬进 test，名字不变             | 纯移动，test/test.txt |
| mv new.txt test/another.txt | test/ 存在，another.txt 不存在 | 搬到 test/ 下，并叫 another.txt | 移动 + 改名           |
| mv a.txt test               | 当前目录没有test               | 搬到当前目录，并改名            | 纯改名                |

`mv test.txt test/`

![image-20261222163432661](https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/image-20261222163432661.png)

`mv new.txt test/another.txt`

![image-20261222163553492](https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/image-20261222163553492.png)

`mv a.txt test`

![image-20261222163635608](https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/image-20261222163635608.png)

### 关于rm删除一定一定一定一定要慎用！！！

```
touch temp_test.txt
rm temp_test.txt
ls                # 找不到了
```

所以在Linux中rm删除文件，没有了就是真的没有了，对于重要文件一定不要用rm,这里用测试文件来演示

![image-20261222164632105](https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/image-20261222164632105.png)

可以：

```
touch kee.txt
mkdir -p ~/.trash
mv kee.txt ~/.trash/
ls ~/.trash/      # 还在，能找回
```

![image-20261222164656090](https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/image-20261222164656090.png)

```
clear #清屏
```

![image-20261222164830835](https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/image-20261222164830835.png)

![image-20261222164840996](https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/image-20261222164840996.png)

```
head -n 5 a.txt #查看前五行
tail -n 5 a.txt #查看后五行
wc -l a.txt #查看一共有多少行
```

![image-20261223093248866](https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/image-20261223093248866.png)

### 与权限有关的指令

```
ls -l 文件名 #查看某一个文件的权限
ls -l #查看所有文件的权限
```

![image-20261223093903792](https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/image-20261223093903792.png)

#### 这10位权限怎么看

![image-20261223094003591](https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/image-20261223094003591.png)

| 位置       | 含义            | 例子                         |
| ---------- | --------------- | ---------------------------- |
| 第 1 位    | 文件类型        | - 普通文件，d 目录，l 软链接 |
| 第 2-4 位  | 属主权限（u）   | rwx 或 rw- 或 ---            |
| 第 5-7 位  | 属组权限（g）   | 同上                         |
| 第 8-10 位 | 其他人权限（o） | 同上                         |

```
-  rw-  ---  ---
   ▔▔▔  ▔▔▔  ▔▔▔
   属主  属组  其他
   读写  无   无
```

**除了第一位，剩下的都是三个三个一组**

#### 改权限

```
chmod 755 a.txt #修改a.txt这个文件的权限
```

![image-20261223094301369](https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/image-20261223094301369.png)

**755这个数字怎么来的？有什么含义？**

先了解不同字母表示什么有什么权限：

| 符号 | 权限                | 对应数字 |
| ---- | ------------------- | -------- |
| r    | read也就是读的权限  | 4        |
| w    | write也就是写的权限 | 2        |
| x    | 执行                | 1        |
| -    | 无                  | 0        |

**所以755：   属主权限（7）   属组权限（5）   其他权限 （5）**

**7=4+2+1  rwx  有读写执行的权限**

**5=4+1  r+x    有读和执行的权限**

| 数字组合 | 对应权限  | 通俗含义                                       |
| -------- | --------- | ---------------------------------------------- |
| 755      | rwxr-xr-x | 属主全权限，其他人只能读+执行（脚本/程序常用） |
| 644      | rw-r--r-- | 属主读写，其他人只读（普通文件常用）           |
| 600      | rw------- | 只有属主能读写（私钥文件就要 600）             |
| 777      | rwxrwxrwx | 所有人全能（危险！CTF 里见 777 往往有漏洞）    |
| 444      | r--r--r-- | 所有人只读（只读保护）                         |

#### umask默认掩码

```
umask
```



![image-20261223095506502](https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/image-20261223095506502.png)

这个0022是什么意思呢？

这是系统在生成文件时，要扣除的权限，第一位是特殊权限一般不用管，后三位022是真的掩码

```
umask -S #更直观
```



![image-20261223095733862](https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/image-20261223095733862.png)

怎么扣除的呢？最高权限-022
新建文件：666（文件的最高权限是这个） 扣掉 022 → 644  (rw-r--r--)
新建目录：777（目录的最高权限是这个） 扣掉 022 → 755  (rwxr-xr-x)

作用：通过控制权限，让文件默认安全

#### 关于grep(CTF常用)

```
grep "尤其是" a.txt #grep "关键词" 目标文件
grep -r "flag" ./ —— 整个目录递归搜
```

![image-20261223101822571](https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/image-20261223101822571.png)

```
history #查看历史指令
```

![image-20261223101914963](https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/image-20261223101914963.png)

```
ping baidu.com —— 测网络通不通（Ctrl+C 停止）
```

![image-20261223102221991](https://zelia-avatar-1471520438.cos.ap-guangzhou.myqcloud.com/blog/images/image-20261223102221991.png)

```
curl  https://example.com —— 命令行发 HTTP 请求
ip a #查本机ip

```

