**[English](Uploading-your-RP‐1-Save-to-the-Career-Log)** ｜ **中文** ｜ [中文目录](zh-index)

# 把 RP-1 存档上传到生涯日志

[RP-1 Career Log 网页应用](https://rp1careerlog.com/)（社区爱称「Spyware」*）是拿自己的 RP-1 存档和其他玩家比较的最佳场所。上传存档的过程相当简单。

###### *其实并不是间谍软件

首先，打开上面链接的网站，在右上角用你的 GitHub 账号[登录](https://rp1careerlog.com/Identity/Account/Login)。如果你还没有 GitHub 账号，需要先[注册](https://github.com/signup)一个。

<img src="https://i.imgur.com/ZZoVcsV.png" height="400"/>

登录后，点击右上角你的名字。

<img src="https://i.imgur.com/K0K8UeG.png" height="400"/>

向下滚动，填写这些信息，在网站上新建一个生涯。填完点「Save」。这些信息之后随时可以修改。

<img src="https://i.imgur.com/lvS8JtA.png" height="400"/>

向上滚，找到你新生涯的 token（中间那个值），复制到剪贴板。

###### 不要把你的 token 分享给任何人！否则他们就能往你的生涯日志里写存档。

<img src="https://i.imgur.com/xEmv4ct.png"/>

最后，打开 KSP，进入 RP-1 菜单，切到「Career Log」标签页。把刚才保存的 token 填进「Token」框，并在「Server URL」框里填下面这串地址：
`https://rp1careerlog.com/api/CareerLogs/`

<img src="https://i.imgur.com/rbr9u4w.png" height="400"/>

点「Export to Web」，就完成了！请注意，生涯日志不会在你游戏时自动上传；每次想更新网站上的数据，都要手动点一次「export to web」。点完之后，通常几秒内就会更新。

在网站上，你可以点「Logs」看别人的生涯日志，或点「Records」看速通玩家们刷出的最快纪录。

###### 注意：如果你想看某条纪录完成的确切时间（而不只是日期），可以这样做：打开开发者控制台（大多数浏览器是 `Ctrl + Shift + I`），切到 network 标签页。然后点你想查看的那条纪录，再点 network 标签页里对应的条目，切到其中的 responses 标签，就能看到每条纪录日志里确切的「date」字段。下面是一个例子：

<img src="https://i.imgur.com/zgBeCav.png" height="400"/>
