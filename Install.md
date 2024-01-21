# 安装与配置

## 安装机器人

1. 从 [Releases](https://github.com/chr233/XinjingdailyBot/releases) 下载编译好的文件, 并解压
2. 参考 [配置说明](#配置说明) 修改机器人配置文件 `appsettings.json`, 首次启动需要配置 `BotToken`, `AcceptChannel`, `RejectChannel` 项, 其余可选
3. 运行 `XinjingDailyBot.WebAPI`

## 配置文件说明

配置文件为 `appsettings.json` 默认配置如下:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",

  // 调试模式
  "Debug": false,
  // Swagger
  "Swagger": true,
  "Statistic": true,
  // 机器人设置
  "Bot": {
    "BotToken": "",
    "Proxy": null,
    "ThrowPendingUpdates": false,
    "AutoLeaveOtherGroup": false,
    "SuperAdmins": [],
    "EnablePlanPost": false,
    "PostSecondMenu": true
  },
  "Channel": {
    "ReviewGroup": "",
    "CommentGroup": "",
    "SubGroup": "",
    "AcceptChannel": "",
    "RejectChannel": "",
    "SecondChannel": "",
    "SecondCommentGroup": ""
  },
  // 消息设置
  "Message": {
    "Start": "欢迎使用 心惊报 @xinjingdaily 专用投稿机器人",
    "Help": "发送图片/视频或者文字内容即可投稿"
  },
  // 数据库设置
  "Database": {
    "Generate": true,
    "UseMySQL": true,
    "LogSQL": false,
    "DbHost": "localhost",
    "DbPort": 3306,
    "DbName": "xjb_db",
    "DbUser": "root",
    "DbPassword": "123456"
  },
  // 投稿设置
  "Post": {
    "EnablePostLimit": true,
    "DailyPaddingLimit": 5,
    "DailyReviewLimit": 5,
    "DailyPostLimit": 5,
    "RatioDivisor": 100,
    "MaxRatio": 10,
    "PureRetuens": true,
    "PureHashTag": true,
    "PureWords": "",
    "PostExpiredTime": 3
  },
  // IpInfo设置
  "IpInfo": {
    "Token": ""
  },
  // 计划任务
  "Schedule": {
    "Cron": {
      // 处理过期稿件
      "ExpiredPostTask": "0 0 0 * * ?",
      // 定时发布广告
      "PostAdvertiseTask": "0 0 9 * * ?",
      // 拒绝频道定时置顶
      "RejectChannelTask": "0 0 0 * * ?",
      // 已排期稿件定时发布
      "PlanedPostsTask": "0 0 0 * * ?",
      // 定时更新审核群审核状态
      "ReviewStatusTask": "0,30 * * * * ?"
    }
  }
}
```

|     节     |        配置项         |   类型   |                     默认值                     | 必须 | 说明                                                                                                        |
| :--------: | :-------------------: | :------: | :--------------------------------------------: | :--: | ----------------------------------------------------------------------------------------------------------- |
|     无     |        `Debug`        |  `bool`  |                    `false`                     |      | 是否开启调试模式                                                                                            |
|     -      |           -           |    -     |                       -                        |  -   |                                                                                                             |
|     无     |       `Swagger`       |  `bool`  |                    `false`                     |      | 是否开启 Swagger                                                                                            |
|     无     |      `Statistic`      |  `bool`  |                     `true`                     |      | 是否开启使用情况统计(仅用于统计日活,不会发送隐私数据)                                                       |
|     -      |           -           |    -     |                       -                        |  -   |                                                                                                             |
|   `Bot`    |      `BotToken`       | `string` |                                                |  ✔️  | 机器人 Token                                                                                                |
|   `Bot`    |        `Proxy`        | `string` |                     `null`                     |      | 代理地址, 支持 http 和 sock5                                                                                |
|   `Bot`    | `ThrowPendingUpdates` |  `bool`  |                    `false`                     |      | 启动时是否忽略机器人离线时产生的 Update                                                                     |
|   `Bot`    | `AutoLeaveOtherGroup` |  `bool`  |                    `false`                     |      | 是否自动离开无关群组                                                                                        |
|   `Bot`    |     `SuperAdmins`     | `int[]`  |                       []                       |      | 超级管理员 数字 ID 列表                                                                                     |
|   `Bot`    |   `EnablePlanPost`    |  `bool`  |                    `false`                     |      | 启用延时投稿功能                                                                                            |
|   `Bot`    |   `PostSecondMenu`    |  `bool`  |                    `false`                     |      | 第二频道投稿按钮放在一级菜单还是二级菜单, `true`: 二级菜单中, `false`: 一级菜单中 (需要设置`SecondChannel`) |
|     -      |           -           |    -     |                       -                        |  -   |                                                                                                             |
| `Channel`  |     `ReviewGroup`     | `string` |                                                |      | 审核群组 ID                                                                                                 |
| `Channel`  |    `CommentGroup`     | `string` |                                                |      | 评论群组 ID                                                                                                 |
| `Channel`  |      `SubGroup`       | `string` |                                                |      | 闲聊群组 ID                                                                                                 |
| `Channel`  |    `AcceptChannel`    | `string` |                                                |  ✔️  | 审核通过频道 ID                                                                                             |
| `Channel`  |    `RejectChannel`    | `string` |                                                |  ✔️  | 审核拒绝频道 ID                                                                                             |
| `Channel`  |    `SecondChannel`    | `string` |                                                |      | 第二发布频道 ID                                                                                             |
| `Channel`  | `SecondCommentGroup`  | `string` |                                                |      | 第二发布频道的评论区 ID                                                                                     |
|     -      |           -           |    -     |                       -                        |  -   |                                                                                                             |
| `Message`  |        `Start`        | `string` | "欢迎使用 心惊报 @xinjingdaily 专用投稿机器人" |      | 使用 /start 命令显示的欢迎语                                                                                |
| `Message`  |        `Help`         | `string` |      "发送图片/视频或者文字内容即可投稿"       |      | 使用 /help 命令显示语句                                                                                     |
|     -      |           -           |    -     |                       -                        |  -   |                                                                                                             |
| `Database` |      `Generate`       |  `bool`  |                     `true`                     |      | 是否自动生成数据库表                                                                                        |
| `Database` |      `UseMySQL`       |  `bool`  |                     `true`                     |      | 是否使用 MySQL 作为数据库实现                                                                               |
| `Database` |       `LogSQL`        |  `bool`  |                    `false`                     |      | 是否输出 SQL 日志                                                                                           |
| `Database` |       `DBHost`        | `string` |                 `"127.0.0.1"`                  |      | MySQL 主机                                                                                                  |
| `Database` |       `DBPort`        |  `int`   |                     `3306`                     |      | MySQL 端口                                                                                                  |
| `Database` |       `DBName`        | `string` |                   `"xjb_db"`                   |      | 数据库名                                                                                                    |
| `Database` |       `DBUser`        | `string` |                    `"root"`                    |      | 数据库用户名                                                                                                |
| `Database` |     `DBPassword`      | `string` |                   `"123456"`                   |      | 数据库密码                                                                                                  |
|     -      |           -           |    -     |                       -                        |  -   |                                                                                                             |
|   `Post`   |   `EnablePostLimit`   |  `bool`  |                    `false`                     |      | 是否启用每日投稿数量限制                                                                                    |
|   `Post`   |  `DailyPaddingLimit`  |  `int`   |                      `5`                       |      | 每日待定稿件数量上限                                                                                        |
|   `Post`   |  `DailyReviewLimit`   |  `int`   |                      `5`                       |      | 每日审核中稿件数量上限基数                                                                                  |
|   `Post`   |   `DailyPostLimit`    |  `int`   |                      `5`                       |      | 每日通过以及未通过稿件数量上限基数                                                                          |
|   `Post`   |    `RatioDivisor`     |  `int`   |                     `100`                      |      | 每日投稿数量上限倍率除数                                                                                    |
|   `Post`   |      `MaxRatio`       |  `int`   |                      `10`                      |      | 每日投稿数量上限最高倍率                                                                                    |
|   `Post`   |     `PureRetuens`     |  `bool`  |                     `true`                     |      | 是否启用回车过滤开关                                                                                        |
|   `Post`   |     `PureHashTag`     |  `bool`  |                     `true`                     |      | 是否启用标签过滤开关                                                                                        |
|   `Post`   |      `PureWords`      | `string` |                      `""`                      |      | 过滤稿件和 ID 中的特定字符, 以 `\|` 分隔                                                                    |
|   `Post`   |   `PostExpiredTime`   |  `int`   |                      `3`                       |      | 稿件过期时间                                                                                                |
|     -      |           -           |    -     |                       -                        |  -   |                                                                                                             |
|  `IpInfo`  |        `Token`        | `string` |                                                |      | `/ip` 命令使用, 用于查询 IP 信息, 可选 (前往 https://ipinfo.io/ 获取)                                       |
|     -      |           -           |    -     |                       -                        |  -   |                                                                                                             |
| `Schedule` |        `Cron`         |  `dict`  |                                                |      | 定时任务配置, key 为定时任务名称, value 为 cron 表达式, 例如 ·`0 0 0 * * ?` 代表每天 00:00:00 执行一次      |

> 新安装或者数据库结构变动后一定要修改 `DBGenerate` 为 `true`, 会自动生成数据表, 生成完毕后建议禁用以加快启动速度

---

> `SuperAdmins` 机器人超级管理员的 UserID 列表, 覆盖数据库中的设定, 用户 UserID 可以使用命令 /myinfo 获取

---

> `AcceptChannel` 和 RejectChannel 必须为公开频道, 频道名需要加 `@`, 例如 `@xinjingdaily`

---

> `ReviewGroup`, `CommentGroup`, `SubGroup` 不一定需要是公开频道
> 如果是公开群组, 群组名需要加 `@`, 例如 `@xinjingdailychatroom`
> 如果是私有群组, 可以使用命令 /groupinfo 获取群组的信息, 然后设置为群组的 GroupID

---

> 每日投稿数量上限计算方法:
> 倍数 = 用户累计通过稿件数量 / `RatioDivisor` + 1 (倍数不会超过 `MaxRatio`)
> 每日审核中稿件数量上限 = `DailyReviewLimit` \* 倍数
> 每日通过以及未通过稿件数量上限 = `DailyPostLimit` \* 倍数 (计算时排除拒绝理由为重复的稿件)
> 如果 待定稿件数量达到上限, 或者审核中稿件达到上限, 或者投稿稿件达到上限, 则无法投稿

## 机器人自定义
