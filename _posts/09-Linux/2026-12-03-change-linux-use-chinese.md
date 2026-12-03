---
title: "如何修改 Linux 系统的语言和输入法"
date: 2026-12-03 11:25:00 +0800
categories: [Linux, 修改语言]
tags: [Linux]
description: 如何修改 Linux 系统的语言和输入法
mermaid: true
---

因为之前想将Linux系统换成中文语言，所以在网上查找了很多资料，很多方法都需要下载ibus、fcitx等输入法框架的包，搞起来比较麻烦。后面找到一个简单的方法，在此记录一下。演示用的系统是 Ubuntu 22.04。

首先进Settings（设置），然后进入Region & Language（区域和语言），点开Manage Installed Language。点击Install/Remove Languages，选择Chinese（simplified），然后点击Apply，然后就开始下载了。

![示例一](/assets/img/linux-languages/linux-languages-1.png)

下载完后Language标签页的汉语是灰色的，先不用管，点Regional Formats标签页，将语言换成**汉语（中国）**，然后点击Apply System-Wide，然后就会提示输入密码，输入密码后就会开始安装语言包。

![示例二](/assets/img/linux-languages/linux-languages-2.png)
![示例三](/assets/img/linux-languages/linux-languages-3.png)
![示例四](/assets/img/linux-languages/linux-languages-4.png)

弄完上述内容后就重启系统，重启后就可以在Region & Language（区域和语言）中的Language设置看到**汉语**，选择后重新登陆账号，就可以看到系统界面已经变成中文了。

![示例五](/assets/img/linux-languages/linux-languages-5.png)

接下来是添加中文输入法，在设置里面找到Keyboard（键盘），然后点击Input Sources（输入源），点汉语，里面一般有3种输入法，可以全部添加上。

![示例六](/assets/img/linux-languages/linux-languages-6.png)
![示例七](/assets/img/linux-languages/linux-languages-7.png)

最后验证，一般使用智能拼音那个输入法

![示例八](/assets/img/linux-languages/linux-languages-8.png)
