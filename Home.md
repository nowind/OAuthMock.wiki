## 运行方法
  1. pip i requests webpy pyyaml 建议使用pyenv环境
  2. python main.py 8000
## 扩展其他第三方oauth
  * 新建继承OAuthMock
  * 添加需要mock的方法，名字以Mock方法名，例如getinfo就实现Mockgetinfo
  * return 字典会自动json到字符，其他请返回字符 
  * 在main.py中添加路由，见以下代码
```
  
```