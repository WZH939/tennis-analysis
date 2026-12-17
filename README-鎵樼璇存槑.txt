网球比赛分析系统 - GitHub Pages 托管说明

包里文件：
- index.html（约21KB，页面本体）
- tennis.mp4（约1.9MB，页面引用的视频，必须和 index.html 放在同一目录）
- .nojekyll（空文件，防止 GitHub 处理时出错，一起上传）

操作步骤：
1. 在 GitHub 新建一个公开（Public）仓库，例如 tennis-analysis。
2. 把 index.html、tennis.mp4、.nojekyll 三个文件上传到仓库根目录（不要放在子文件夹里，不要改名）。
3. 打开仓库 Settings -> Pages。
4. Build and deployment 里 Source 选 Deploy from a branch，Branch 选 main，文件夹选 / (root)，点 Save。
5. 等1-3分钟，页面会显示你的链接：https://你的用户名.github.io/tennis-analysis/
6. 把这个链接发给别人，点开就能直接看，不用下载文件。

注意：
- 不要只看仓库里的 index.html，GitHub 仓库页面不会渲染网页，必须用上面生成的 github.io 链接。
- index.html 和 tennis.mp4 必须同目录，改名会导致视频加载不出来。
- 仓库必须公开，私有仓库的 Pages 链接别人打不开。
