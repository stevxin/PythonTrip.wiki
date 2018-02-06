- **基本功能：**
 - 静态资源的web服务器；
 - http协议的反向代理服务器；
 - pop3, smpt, imap4等邮件协议的反向代理；
 - 能缓存打开的文件（元数据）、支持FastCGI（php-fpm）, uWSGI（Python Web Framwork）等协议
 - 模块化（非DSO机制），过滤器zip，SSI，SSL；
			
###web服务相关的功能
***虚拟主机（server）、`keepalive`、访问日志（支持基于日志缓冲提高其性能）、`url rewirte`、路径别名、基于IP及用户的访问控制、支持速率限制及并发数限制；***
			***……***
			
#### Nginx的基本架构