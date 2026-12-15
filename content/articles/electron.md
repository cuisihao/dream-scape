+++
title = '使用Electron开发一款widows桌面应用'
date = 2024-07-16T13:47:36+08:00
draft = false

tags= ['WINDOEWS']

+++

编写第一个桌面应用程序
1.创建一个项目文件夹，并cd到该文件夹下面。
```javascript
npm init
```
![](/images/微信截图_20240716101142.png)
注意： entry point应该是main.js , author和description可以是任何值，但对于应用程序打包是必需的。

2.安装electron
```javascript
npm install --save-dev electron
```
3.配置electron项目的运行命令，在package.json中的scripts下添加start命令
![](/images/微信截图_20240716102342.png)
4.在项目根目录创建一个index.html页面
![](/images/微信截图_20240716102637.png)
5.在项目的根目录下创建一个名为main.js的文件,这个文件是整个应用程序的入口
![](/images/微信截图_20240716102754.png)
然后运行 `npm start`
![](/images/微信截图_20240716104900.png)
6.打包发布应用程序
添加Electron Forge作为你应用的开发依赖，并使用它的import命令来设置Forge的脚手架

```javascript
npm install --save-dev @electron-forge/cli
```
```javascript
npx electron-forge import
```
![](/images/微信截图_20240716113113.png)
```javascript
npx electron-forge import
```
![](/images/微信截图_20240716113209.png)
打开应用
![](/images/微信截图_20240716113422.png)