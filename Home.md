## 快速部署指引

简单几步，部署FISCO BCOS联盟链

* 第一步：下载build_chain.sh脚本

```bash
curl -LO https://github.com/FISCO-BCOS/FISCO-BCOS/releases/download/`curl -s https://api.github.com/repos/FISCO-BCOS/FISCO-BCOS/releases | grep "\"v2\." | sort -u | tail -n 1 | cut -d \" -f 4`/build_chain.sh && chmod u+x build_chain.sh
```

* 第二步：搭建单群组4节点联盟链
```bash
bash build_chain.sh -l "127.0.0.1:4" -p 30300,20200,8545
```

* 第三步：启动FISCO BCOS链
```bash
bash nodes/127.0.0.1/start_all.sh
```

按以上操作，您即可完成一条联盟链的部署，更多详情可查阅[详细教程](https://fisco-bcos-documentation.readthedocs.io/zh_CN/latest/docs/installation.html)

**在本页面右上角点亮star，可快速收藏项目。**


## 技术文档

* [平台介绍](https://fisco-bcos-documentation.readthedocs.io/zh_CN/latest/docs/intro/introduction.html)
* [2.0版本新特性](https://fisco-bcos-documentation.readthedocs.io/zh_CN/latest/docs/what_is_new.html)
* [版本及兼容](https://fisco-bcos-documentation.readthedocs.io/zh_CN/latest/docs/change_log/index.html)
* [安装](https://fisco-bcos-documentation.readthedocs.io/zh_CN/latest/docs/installation.html)
* [教程](https://fisco-bcos-documentation.readthedocs.io/zh_CN/latest/docs/tutorial/index.html)
* [使用手册](https://fisco-bcos-documentation.readthedocs.io/zh_CN/latest/docs/manual/index.html)
* [企业级部署工具](https://fisco-bcos-documentation.readthedocs.io/zh_CN/latest/docs/enterprise_tools/index.html)
* [系统设计](https://fisco-bcos-documentation.readthedocs.io/zh_CN/latest/docs/design/index.html)
* [Web3SDK](https://fisco-bcos-documentation.readthedocs.io/zh_CN/latest/docs/sdk/sdk.html)
* [JSON-RPC API](https://fisco-bcos-documentation.readthedocs.io/zh_CN/latest/docs/api.html)
* [常见问题解答](https://fisco-bcos-documentation.readthedocs.io/zh_CN/latest/docs/faq.html)
* [社区](https://fisco-bcos-documentation.readthedocs.io/zh_CN/latest/docs/community.html)

## 技术文章

* [深度解析系列文章
](http://mp.weixin.qq.com/mp/homepage?__biz=MzU5NTg0MjA4MA==&hid=9&sn=7edf9a62a2f45494671c91f0608db903&scene=18#wechat_redirect/)





