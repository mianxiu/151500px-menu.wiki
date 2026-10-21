# 开发

Windows下安装Python、Node与C++构建环境后，在仓库运行：

```powershell
.\start.ps1
.uild-exe.ps1
python -m unittest discover -s tests
npm --prefix frontend test
```

构建成功后还须核验实际运行入口、插件加载版本及对应PS行为。

[项目结构](https://github.com/mianxiu/15100px-menu/blob/master/docs/DIRECTORY.md) · [构建脚本](https://github.com/mianxiu/15100px-menu/blob/master/build-exe.ps1)
