# Release备忘录

## 2027.0.0

- 内置 2027 年全年数据，依据[国务院办公厅通知][4]，与 `chinesecalendar==1.12.1` 逐日核对一致：248 个工作日、117 个休息日。
- 补班日期：1 月 31 日、2 月 14 日、5 月 8 日、9 月 26 日、10 月 9 日。
- 合并 PR 后按以下步骤发布 Maven Central 包、创建 `v2027.0.0` 标签，并更新 Cloudflare 远程日历。

## 发布步骤

1. 执行`./gradlew clean test`运行单元测试，确保所有测试通过。
2. 修改`gradle.properties`中`version`版本号, 然后执行`./gradlew clean publishAllPublicationsToMavenCentralRepository`发布
3. 登录[maven central repository][1]，检查发布状态，最终状态应为`PUBLISHED`。
4. 根据版本号创建git tag，例如`v2026.0.0`
5. 若涉及年度数据更新，登录[Cloudflare][3]，使用本地的`src/main/resources/workday/years.properties`文件更新`chinese-workday-calendar`桶中的`years.properties`文件

## 参考链接
- [Publishing open source projects to Maven Central][2]

[1]: https://central.sonatype.com/publishing/deployments
[2]: https://vanniktech.github.io/gradle-maven-publish-plugin/central/
[3]: https://dash.cloudflare.com/
[4]: https://www.gov.cn/zhengce/content/202611/content_7085101.htm
