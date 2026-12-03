银色洞洞板作品集

1. 解压整个文件夹，双击 index.html 查看。
2. 上传到 GitHub 时，将整个文件夹内的文件和 assets 文件夹一起上传，index.html 放在仓库根目录。
3. 首页结构在 index.html；外观在 style.css。
4. board.js 只负责固定钉与孔位对齐；关闭脚本仍可使用页面链接。
5. About Me 内容在 about.html。
6. 保留上传的 work1.html 和 week-1.html、week-2.html、week-3.html 的正文；week-4.html、week-5.html、week-6.html 是新增的反思模板。
7. 没有替你新增反思内容。
8. Week 8 和 Week 9 的页面是空白反思模板；首页「Weekly Reflections」里可进入 Week 7、8、9。
9. 在 week 页面添加图片：把图片文件放进 assets 文件夹（例如 assets/week8-chart.png），然后在相应 HTML 正文位置插入：
   <figure>
     <img src="assets/week8-chart.png" alt="用一句话描述图片内容">
     <figcaption>图片说明（可选）</figcaption>
   </figure>
   将 src 改成实际文件路径，并把 alt 改成图片的简短描述。week-images.css 会限制图片宽度并保持比例。上传网站时也要一起上传 assets 文件夹和图片文件。
