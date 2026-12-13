---
title: "C++面向对象基础"
subtitle:
date: 2026-08-16T23:22:06+08:00
slug: ""
draft: false
description:
keywords:
weight: 0
categories: ["C++"]
collections: []
tags: ["C++", "OOP"]
summary:
password:
message:
repost:
  enable: false
  url:
---

**面向对象编程**，Object-Oriented Programming简称OOP。我是先用Python学的，我学的第一门编程语言是C，众所周知C是过程式编程语言没有原生的面向对象特性。当然手动模拟也是可以的，也有正式项目这样做过。而最初的C++就是C with class，不过现在看来C++已经不是C with class那么简单了。现在的C++发展成了一门多范式编程语言，不光有过程式，面向对象式，还有函数式等等，总是就是大杂烩 ~~究极缝合怪~~ ……

咳咳，说回正题。面向对象编程的三大基本特性：封装、继承、多态。C++该有的都有，而且也是比Python要更完善更严格。 
 
C++OOP有两个关键字`struct` 和`class`，虽然都能定义对象，但是它们最大的区别是默认访问权限，`struct`默认是public的，而`class`默认是private的