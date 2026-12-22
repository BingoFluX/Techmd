# 一、codex

## 1.结构

![image-20260826095400194](https://cdn.jsdelivr.net/gh/BingoFluX/Photos/Linux/image-20260826095400194.png)

## 2.角色变化

![image-20260826095534201](https://cdn.jsdelivr.net/gh/BingoFluX/Photos/Linux/image-20260826095534201.png)

## 3.核心概念

![image-20260826101136556](https://cdn.jsdelivr.net/gh/BingoFluX/Photos/Linux/image-20260826101136556.png)

## 4.更新

![image-20260826104723994](https://cdn.jsdelivr.net/gh/BingoFluX/Photos/Linux/image-20260826104723994.png)

## 5.codex 接入api配置文件介绍

![image-20260826105104220](https://cdn.jsdelivr.net/gh/BingoFluX/Photos/Linux/image-20260826105104220.png)

## 6.CCSwitch了解

见：

![image-20260826110040812](https://cdn.jsdelivr.net/gh/BingoFluX/Photos/Linux/image-20260826110040812.png)

## 7.配置定制

### 1.AGENTS.md

![image-20260826110351265](https://cdn.jsdelivr.net/gh/BingoFluX/Photos/Linux/image-20260826110351265.png)

### 2.skill（技能）

![image-20260826110556641](https://cdn.jsdelivr.net/gh/BingoFluX/Photos/Linux/image-20260826110556641.png)

### 3.Rules

![image-20260826111450694](https://cdn.jsdelivr.net/gh/BingoFluX/Photos/Linux/image-20260826111450694.png)

### 4.MCP

## 8.常用命令

### 1.内置命令

```bash
/status  	#查看状态
/side		#侧边对话，不污染主对话，目前codex无法回溯
/model		#切换模型
/compact	#压缩上下文 "不会丢失关键上下文，它会智能保留重要的代码片段和决策信息，仅压缩冗余的对话轮次"
```

### 2.具体演示

| 序号 | 命令    |                             显示                             | 备注 |
| ---- | ------- | :----------------------------------------------------------: | ---- |
| 01   | /status | ![image-20260901111618555](https://cdn.jsdelivr.net/gh/BingoFluX/Photos/Linux/image-20260901111618555.png) |      |
|      |         |                                                              |      |
|      |         |                                                              |      |
|      |         |                                                              |      |

### 2.外部命令

```bash
#查看指定模型的历史对话
codex resume --all
codex --profile volc resume --all
codex --profile deepseek resume --all

```

### 3.内置TUI介绍

![image-20260902180923078](https://cdn.jsdelivr.net/gh/BingoFluX/Photos/Linux/image-20260902180923078.png)

## 9.进阶使用（个人协作习惯约定）

### 1.AGENTS.md

![image-20260826151200853](https://cdn.jsdelivr.net/gh/BingoFluX/Photos/Linux/image-20260826151200853.png)

# 二、火山方舟薅羊毛

## 1.50万token使用方法

1.

![image-20260911111814358](https://cdn.jsdelivr.net/gh/BingoFluX/Photos/Linux/image-20260911111814358.png)

2.

![image-20260911112108791](https://cdn.jsdelivr.net/gh/BingoFluX/Photos/Linux/image-20260911112108791.png)

3.

![image-20260911112005331](https://cdn.jsdelivr.net/gh/BingoFluX/Photos/Linux/image-20260911112005331.png)

4.

![image-20260911112655427](https://cdn.jsdelivr.net/gh/BingoFluX/Photos/Linux/image-20260911112655427.png)

5.

![image-20260911112909216](https://cdn.jsdelivr.net/gh/BingoFluX/Photos/Linux/image-20260911112909216.png)

![image-20260911134129303](https://cdn.jsdelivr.net/gh/BingoFluX/Photos/Linux/image-20260911134129303.png)

## 2.sdf翻译使用

![image-20261127104645507](assets/image-20261127104645507.png)

-  https://ark.cn-beijing.volces.com/api/v3   base url 只填这一部分
- 模型名字要一致，提供者随意