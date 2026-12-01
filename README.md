# 侯彦彬的个人主页

访问地址：https://hybin125.github.io/hyb/

基于 [Academic Pages](https://github.com/academicpages/academicpages.github.io)，保留其 Jekyll 布局、响应式导航和明暗主题。模板来源提交：`c433dbd4f9f8295b9c010e33d764699220abf83b`，许可证见 [LICENSE](LICENSE)。

## 更新内容

- 姓名、头像、联系邮箱：`_config.yml` 与 `images/profile.jpg`。
- 首页介绍：`_pages/about.md`。
- 教育背景：`_data/education.yml`。
- 论文：`_publications/`，当前收录 FROD；未添加未提供的 DOI、PDF 或代码链接。
- 荣誉与证书：`_data/honors.yml`、`_data/certificates.yml`。
- 导航：`_data/navigation.yml`；样式微调：`_sass/_personal.scss`。

页面仅包含个人介绍、教育、科研成果和荣誉证书，不包含实习经历、项目经历或专业技能，也不上传求职简历原件与手机号。

## 发布与本地预览

`main` 分支更新后，GitHub Actions 自动构建并部署。保留 `url: https://hybin125.github.io`、`baseurl: /hyb` 与 Pages 的 GitHub Actions 发布方式。

本地需要 Ruby、Bundler 和 Node.js：

```sh
bundle install
npm install
npm run build
bundle exec jekyll serve
```

打开 http://localhost:4000/hyb/ 查看。
