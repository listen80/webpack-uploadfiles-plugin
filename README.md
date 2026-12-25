# webpack-uploadfiles-plugin

## 安装

`npm install webpack-uploadfiles-plugin --save-dev`

或

`yarn add webpack-uploadfiles-plugin --dev`

## 预览

<https://listen80.github.io/webpack-uploadfiles-plugin/>

## 说明

Webpack 插件：开发过程中保存文件、编译完成后自动将产物上传到服务器；内置缓存，可避免重复上传相同文件，提高上传效率。

## 配置
```js
var webpackUploadfilesPlugin = require('webpack-uploadfiles-plugin');

module.exports = {
  //...
  plugins: [
    //...
    new webpackUploadfilesPlugin({
      // 服务器地址，需替换为实际值
      host: 'host',
      // 服务器端口号，需替换为实际值
      port: 'port',
      // 登录服务器的用户名，需替换为实际值
      username: 'username',
      // 登录服务器的密码，需替换为实际值
      password: 'password',
      // 本地待上传文件的目录，默认为 dist
      from: 'dist',
      // 当前工作目录，默认为 dist；cwd 下的文件路径会去除前缀后再拼到远程目录
      cwd: 'dist',
      // 服务器上的远程目录，需替换为实际值
      to: 'remote_dir',
      // 开始上传时的提示信息
      start: '开始上传',
      // 上传成功时的提示信息
      end: '上传成功',
      // 需要上传的文件扩展名列表，空数组表示上传所有文件
      ext: []
    })
    //...
  ]
};
```