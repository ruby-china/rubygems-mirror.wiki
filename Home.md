## FAQ

* [关于 Windows 下证书无法验证问题 (certificate verify failed)](#关于-windows-下证书无法验证问题-certificate-verify-failed)

### 关于 Windows 下证书无法验证问题 (certificate verify failed)

> ruby 没有包含 SSL 证书，所以 https 的链接被服务器拒绝。
> 
> 解决方法很简单，首先在这里下载证书 [http://curl.haxx.se/ca/cacert.pem](http://curl.haxx.se/ca/cacert.pem), 然后再环境变量里设置 `SSL_CERT_FILE` 这个环境变量，并指向 `cacert.pem` 文件。

```bash
set SSL_CERT_FILE=C:\path\to\cacert.pem
```

来源 [https://gist.github.com/fnichol/867550](https://gist.github.com/fnichol/867550)

--------

如果你实在解决不了 SSL 的问题，请用 `HTTP` 协议的方式: `http://gems.ruby-china.org`