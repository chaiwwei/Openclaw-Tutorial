# 001-Install by PNPM for Windows

## 前提条件：
- 安装了Nodejs和NPM
- 获取了大语言模型API Key

## Step 1: 安装PNPM

如果已安装，跳到下一步。

``` bash
#在CMD窗口，输入命令, 并回车
npm install -g pnpm
```

## Step 2: 安装Openclaw

``` bash
#在CMD窗口，输入命令，并回车
pnpm add -g openclaw@latest
```
出现openclaw以及版本号，则表明安装成功
## Step 3: 配置Openclaw

``` bash
#在CMD窗口，输入命令, 并回车
openclaw onboard --install-daemon
```
接下来需要进行一列的选项配置，使用方向键进行选择，并回车确定

几个关键的选项：

1. I understand this is personal-by-default and shared/multi-user use requires Lock-down. Continue? (选yes)

2. Setup Mode (选Quickstart)

3. Model/auth Provider (这里根据自己拥有的API Key选择)

4. 其他选项，可以选择skip for now

### Step 4: 开启网关

``` bash
#在CMD窗口，输入命令，并回车
openclaw gateway --port 18789
```

openclaw默认运行在端口18789, 所以上面的命令也可以省略成openclaw gateway


## Step 5: Control UI访问

``` bash
#在CMD窗口，输入命令，并回车
openclaw dashboard
```
查看Dashboard URL: http://127.0.0.1:18789/#token=***(每个人的Token不一样)

复制链接到浏览器，即可通过浏览器与openclaw交流。

其他Channel访问（例如，微信和飞书）见文档XXX。

### 常见问题

1. PNPM命令不可用

通常是因为npm没有安装在默认路径。

解决方法：输入pnpm setup，然后关掉命令行终端。

2. 模型不在配置列表中

见XXX

3. 