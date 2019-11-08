网易云音乐 API 使用了 [MKOnlineMusicPlayer](https://github.com/mengkunsoft/MKOnlineMusicPlayer)

你可以根据他们的教程搭建一个自己的 API 来使用。

配置文件默认的 cdn.zerodream.net 是我自己的 API，不保证长期稳定有效，建议自行搭建。

搜索页面默认也是使用了我的 API cdn.zerodream.net，可以自行编辑 search.php 来修改 API 地址。

### 关于搜索歌曲永远都返回未搜索到结果的问题

这是由于你的账号被网易云音乐限制搜索了，请换个小号或者借别人账号的 Cookie 填到 MKOnlineMusicPlayer API 的 api.php
```
$netease_cookie = "这里填写 Cookie";
```
即可。