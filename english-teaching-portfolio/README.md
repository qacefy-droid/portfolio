# 高中英语教学设计与互动资源作品集

这是强方圆的英语教学作品集网站，呈现阅读理解、以写作为导向的主题词汇教学、非谓语动词递进式专题课程，以及一页 A4 简历。

## 公网地址

https://qacefy-droid.github.io/portfolio/english-teaching-portfolio/

## 目录结构

- `index.html`：作品集首页
- `reading/index.html`：The Lost Art of Waiting · 精读课
- `vocabulary/index.html`：Low-carbon Campus · 从词块到写作
- `grammar/index.html`：非谓语动词递进式专题课程总览
- `grammar/lesson-01/`—`grammar/lesson-06/`：六节连续课程
- `resume/index.html`：一页 A4 简历（二维码已内嵌，可直接打印）
- `resume/resume.pdf`：简历 PDF
- `assets/css/portfolio.css`、`assets/js/portfolio.js`：作品集自身样式与交互
- `assets/images/`：页面真实截图与二维码图片

## 原始资源对应关系

原始教学网页均保留在工作区根目录，未做修改。站点中的对应页面由 `_tools/build-site.mjs` 复制后生成，只在页首加入作品集导航条和返回首页入口，原有教学内容、例题与互动逻辑均保留：

| 站点页面 | 原始文件 |
| --- | --- |
| `reading/index.html` | `The-Lost-Art-of-Waiting-精读课.html` |
| `vocabulary/index.html` | `环保主题词汇.html` |
| `grammar/lesson-01/index.html` | `非谓语/长难句.html` |
| `grammar/lesson-02/index.html` | `非谓语/非谓语主动表被动.html` |
| `grammar/lesson-03/index.html` | `非谓语/主表被(2).html` |
| `grammar/lesson-04/index.html` | `非谓语/简单句-复合句.html` |
| `grammar/lesson-05/index.html` | `非谓语/从句简化第二弹.html` |
| `grammar/lesson-06/index.html` | `非谓语/非谓语终极.html` |

## 本地预览

直接打开 `index.html`，或在此目录下启动任意静态文件服务器（例如 `python -m http.server 8080`）。

## 维护

- 简历源模板为工作区 `_tools/resume.template.html`，运行 `node _tools/build-resume.mjs` 可重新生成内嵌二维码的简历页面；随后用浏览器打印为 A4 PDF。
- 二维码由 `_tools/make-qr.cjs` 生成，使用网址 `https://qacefy-droid.github.io/portfolio/english-teaching-portfolio/`、H 级纠错与 4 模块留白。如站点地址变化，需要重新生成二维码并更新简历。
- 六节课的 HTML、CSS、JS 均来自原始课件；页面内的学习进度保存在访问者浏览器本地。
