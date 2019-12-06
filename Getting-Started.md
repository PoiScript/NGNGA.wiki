## 安装

> NGNGA 目前仅支持 Android 系统。

### Android

你可以在 GitHub 的 [releases](https://github.com/PoiScript/NGNGA/releases) 下载到预先编译好的 apk 文件，也可以从源码[重新编译](https://github.com/PoiScript/NGNGA/wiki/%E5%BC%80%E5%8F%91#%E6%89%93%E5%8C%85)。

## 登陆

> NGNGA 目前仅支持 Cookie 登陆。

### Cookie 登陆

实际上，我们只需要 `ngaPassportUid` 和 `ngaPassportCid` 这两个 Cookie 就能完成登陆。

获取 Cookie 的方式多种多样，这里推荐直接使用浏览器自带的开发者工具：

<details><summary>通过开发者工具 获得 Cookie 的方式</summary>
<p>

1. 确保已在电脑的网页端上登陆；

2. 打开开发者工具，不同的浏览器的打开方式有所不同，一般使用快捷键 <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>I</kbd> 即可；

![Screenshot_20191206_212811](https://user-images.githubusercontent.com/17513314/70326441-9183ec80-186f-11ea-8629-d9b87299eef4.png)

3. 打开网络（Network）标签，然后按 F5 刷新页面；

4. 点击请求，在请求标头（Request Headers）中找到需要的 Cookie：

![2019-12-06_22-12](https://user-images.githubusercontent.com/17513314/70329062-7916d080-1875-11ea-88b9-dae1fece66d8.png)

</p>
</details>