---
title: Samsung Galaxy Watch 9港版 连接国行手机
date: 2026-11-26 20:48:00
updated: 2026-11-26 20:48:00
categories: hardware
tags: 
    - 三星
    - 手表
    - Galaxy Watch
    - 三星手表
---
## 环境
- 手机：荣耀 Magic8 国行(特点为GMS是阉割版)
- 手表 Galaxy Watch 9 44mm BT 港版

## 快速开始
**不要开代理，不要开代理，不要开代理！**
- 关闭手机的 GMS，最好将Google系应用停用
- 安装指定版本的 [Werable](../source/files/galaxy-watch9-connect/Werable.apk "Werable") (包名：com.samsung.android.app.watchmanager，版本名：2.2.59.24061361)
- 打开手机蓝牙，**在设置中的蓝牙界面完成与手表的配对**
- 打开Werable后，正常情况下会弹出要求更新Werable，在软件内更新(**切勿走Google Play渠道更新**) 
- 接下来，走正常配对流程，期间Werable会自动下载 Watch Manager 和 Wear OS by Google(包名：com.google.android.wearable.app.cn 版本号：2.68.201.724051215.le)(安装后均点击完成，不要打开)
- 后续正常流程配对即可，配对完成后可以将关闭的 GMS重新开启

### 原理
大概是之前的Werable旧版本是有对国行的环境做适配了，随着三星退出国内市场，目前Google Play上最新版的Werable对国行手机有各种各样的适配性问题，关闭代理和GMS后，Werable认定你的手机为国行且在中国大陆使用，弹出了更新，通过这种更新的方法下载到了某个神秘的仍旧对国行支持较好的包，且该版本提供了对 Galaxy Watch 9的支持。

### 对以上步骤看法
以上步骤为询问野生技术人员求助后获得的，个人认为：
- Google系应用应该不需要删除，只需要停用 GMS即可
- 可以直接用新版本的安装包，而不是通过旧版本再升级 ~~(感觉这有点蠢)~~

## 常见问题

### 手表断连
通过这种方式连接的三星手表似乎很容易断连，且断连后再次连接手表会重置 ~~(三星的小巧思)~~ 目前我自己也在研究中，网上也有其他方法，后续可能会再写(水)一期说一下我的解决方案

### 其他问题(以下问题若按照快速开始中的操作，理论上不会发生)
以下问题均为本人尝试过程中遇到的 ~~(三星的小巧思)~~

#### 此手机不支持该手表
![此手机不支持该手表](../source/images/galaxy-watch9-connect/1.webp)
此问题为直接在软件内连接导致，三星手表和手机要求为同一销售区域(如国行手机只能连接国行手表，如港行手机只能连接港行手表) ~~(三星的小巧思)~~

#### Werable内点击配对手表无反应
大概率为 Werable版本太旧，尝试更新版本

#### 配对后要求安装 Watch Manager
此处我出现过两个问题，一个是跳转后自动打开的Google Play显示无该应用，一个是能正常下载，下载后仍旧无法使用，推测为这种方式下载的 Watch Manager 版本不对，对国行手机不支持

#### Google服务条款处闪退
![Google服务条款处闪退](../source/images/galaxy-watch9-connect/2.webp)
疑似为GMS是阉割版导致的

## 鸣谢
感谢酷安@不是脚趾的 [帖子](https://www.coolapk.com/feed/72704372?s=NjJmZjAwOTQyYmNkNDQyZzZiMDhlMDdjega1673)
感谢野生技术人员提供的指导