## FAQ

* [关于 Windows 下证书无法验证问题 (certificate verify failed)](#关于-windows-下证书无法验证问题-certificate-verify-failed)

### 关于 Windows 下证书无法验证问题 (certificate verify failed)

> ruby没有包含SSL证书，所以Https的链接被服务器拒绝。
> 
> 解决方法很简单，首先在这里下载证书(http://curl.haxx.se/ca/cacert.pem), 然后再环境变量里设置SSL_CERT_FILE这个环境变量，并把value指向这个文件

```bash
set SSL_CERT_FILE=C:\path\to\cacert.pem
```

来源 [https://gist.github.com/fnichol/867550](https://gist.github.com/fnichol/867550)

--------

如果你实在解决不了 SSL 的问题，请用 `HTTP` 协议的方式: `http://gems.ruby-china.org`