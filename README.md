# AIGVD 独立预约网页 · GitHub Pages 版

保留原页面风格、中英双语、UTC 10:00–17:00（周一至周五，每次30分钟，最后一场16:30–17:00），三个候选时间由团队人工确认。会议邀请由团队通过 Google Meet 发出。

## 1. 开通邮件接收（必须先做）
1. 打开 https://formspree.io/ ，用研究院账号注册；验证邮箱。当前收件人计划为 syzhu20@outlook.com，如使用其他账号，先在 Account → Linked Emails 添加并验证此邮箱。
2. 在 Dashboard 点击 + Add New → New Form，命名 AIGVD Private Visit。Workflow → Actions → Email（旧界面也可能在 Settings → Target Email）选定已验证的收件地址，保存。检查服务的套餐限额、反垃圾设置及数据处理要求。
3. 当前 Form Endpoint 已配置为 https://formspree.io/f/xnpvjlpk，无需再修改 index.html。请确认该表单的 Email action 指向已验证的收件邮箱。不要公开 API 密钥、密码或访问令牌。

## 2. 发布到 GitHub Pages
1. 打开 https://github.com/new ，创建 repository，例如 aigvd-booking。免费账号一般使用 Public repository。请勿在代码库上传客户资料或邮件。
2. 上传本文件夹内的 index.html（必须位于仓库根目录），可同时上传 README.md 和 .nojekyll（可选），Commit changes。
3. 仓库 Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main / (root) → Save。
4. 在 Pages 查看实际生成的公开网址，打开该网址，确认页面正常；把实际网址填入 IGF 的 One-to-one Meeting Calendar 的 URL 栏，Link text 可填 Book a One-to-One Meeting with AIGVD。

## 3. 测试
使用正式 GitHub Pages 网址而不是本地 HTML / 聊天预览。选择三个 UTC 时段，填写测试姓名、邮箱，Review request → Send visit request。只有 Formspree 确认接收后才显示成功；成功不代表邮件已经到达。检查 Formspree Submissions 中的三个候选时间和 Outlook 收件箱（含垃圾邮件）。如果只收到后台记录，检查 Workflow 的 Email action 和收件人验证。若提交失败，检查 endpoint、服务域名限制、网络、反垃圾设置和套餐限额。测试通过再对外分享。

## 4. 日常管理
客户不用安装任何应用、复制资料或手动发邮件。团队收到申请后选一个 UTC 时间，通过 Google Calendar 发送 Google Meet 邀请。不要在公开 GitHub 仓库保存预约信息。预约资料由 Formspree 处理；正式上线前请团队确认其数据处理和隐私合规要求。

本包不依赖 Netlify。已填入实际 Formspree Endpoint；真实提交和邮件投递仍需发布后测试。GitHub Pages 本身不会发邮件；本包没有包含密码或密钥。原页面保留从 UTC 明天起90天内工作日的候选日期限制。

官方资料：https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
https://help.formspree.io/articles/form-and-project-settings/changing-a-form-email-address
