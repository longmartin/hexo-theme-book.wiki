# 下载主题
安装需确认你的 Hexo 版本在 3.0 以上，以及 Node 版本为 6.x 以上，在 Hexo 根目录，执行以下命令。

git clone https://github.com/longmartin/hexo-theme-book.git

# 使用主题
打开站点配置文件blog/_config.yml, 更改如下字段：

theme: mellow
# 安装依赖
- hexo-generator-search - local search搜索
- hexo-generator-topindex - 文章置顶
- hexo-helper-qrcode - 二维码分享
- hexo-renderer-less - less解析器
- npm install --save hexo-generator-search hexo-generator-topindex hexo-helper-qrcode hexo-ren