王开成 · 个人作品集网站
=====================================

【打开方式】
- 直接双击 index.html（Chrome / Edge / Safari 均可），无需服务器、无需联网。
- 部署上线：把整个“王开成个人网站”文件夹上传到任意静态托管（GitHub Pages / Netlify / Vercel / 阿里云 OSS 等）即可。

【目录结构】
index.html            单页网站（内联 CSS / JS，无需构建）
assets/img/*.jpg      图片（剧照、海报、片尾字幕截图）
assets/audio/bgm.mp3  背景音乐：李好《心做し》（唯美钢琴版），74 秒循环

【功能说明】
- 首屏点击“进入作品集”后开始播放背景音乐（浏览器要求用户点击后才能播放音频）；右下角“配乐”按钮可随时开关。
- 首屏静帧自动轮播（Ken Burns 缓慢推近）+ 底部滚动字幕条。
- 顶部导航、滚动阅读进度条、滚动渐显、数字滚动、《绿人》入选数据动画。
- 点击任意剧照 / 海报 / 片尾字幕截图可放大查看（灯箱），Esc 或点击空白处关闭。
- 响应式布局，手机 / 平板 / 桌面均可浏览。

【如何修改】
- 文字：直接编辑 index.html 中对应段落（文件编码 UTF-8）。
- 换图：替换 assets/img/ 下的同名文件，或修改 HTML 里的 src。
- 换配乐：替换 assets/audio/bgm.mp3（其它格式请同步改 <audio> 的 src）。

【目录结构补充】
assets/files/wang-kaicheng-resume.pdf    简历 PDF（供页面底部“下载简历 PDF”按钮使用）
assets/files/wang-kaicheng-resume.docx   简历 Word 版（供“下载 Word 版”按钮使用）

【发布上线】
- 整个“王开成个人网站”文件夹已可直接上传到任意静态托管（Netlify Drop / GitHub Pages / Vercel / 腾讯云 EdgeOne Pages / 阿里云 OSS 等），无需构建。
- 页面底部两个下载按钮指向 assets/files/ 内的同名文件，替换简历文件后保持文件名即可。

【说明】
- 背景配乐：李好《心做し》（唯美钢琴版），仅作作品集氛围音乐使用。
- 公网发布后，页面上的手机号和邮箱对所有人可见；如不希望被搜索引擎收录，可在 index.html 的 <head> 里加 <meta name="robots" content="noindex">。

【在线地址（GitHub Pages）】
https://wkc-00.github.io/wkc-portfolio/
仓库：https://github.com/WKC-00/wkc-portfolio （Public）
更新方法：改好 index.html / 替换 assets/files/ 里的简历后，在 GitHub 仓库页面
  Add file → Upload files 上传覆盖并 Commit；约 1 分钟后同一网址自动生效。
已加 <meta name="robots" content="noindex">，不会被搜索引擎收录；要去掉就删掉 index.html </head> 前这一行。
