在又拍云上存储了一下静态资源, 主页是针对项目的资源. 使用域名:

```
repo-cdn.b0.upaiyun.com
```

大致约定了项目名作为路径. 比如 tiye.me 的资源就存储在:

```
http://repo-cdn.b0.upaiyun.com/tiye.me/main.81c4ea98.css
```

上传资源方案:

```bash
upx put cirru.png logo/cirru.png
```

批量上传资源方案:

```bash
ls -1 dist | xargs -I % upx put dist/% coworkflow/%
```

### 共享资源

* http://repo-cdn.b0.upaiyun.com/logo/cirru.png
* http://repo-cdn.b0.upaiyun.com/logo/mvc-works.png
* http://repo-cdn.b0.upaiyun.com/logo/tiye.jpg
* http://repo-cdn.b0.upaiyun.com/logo/cumulo.png
* http://repo-cdn.b0.upaiyun.com/favored-fonts/main.css
* http://repo-cdn.b0.upaiyun.com/favored-fonts/hind.css
* http://repo-cdn.b0.upaiyun.com/favored-fonts/josefin-sans.css
* http://repo-cdn.b0.upaiyun.com/favored-fonts/ionioncs-2.0.1/cheatcheet.html
