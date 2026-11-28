把你要用的声音文件放到这个文件夹里（支持 .mp3 / .wav / .ogg / .m4a），
然后在 index.html 顶部的 AUDIO 配置里写上文件名。

建议文件名和用途：
  jumpscare.mp3  跳吓尖叫（1~2 秒，够响）
  whisper.mp3    耳语（1~2 秒）
  drone.mp3      低频环境音（循环）
  heartbeat.mp3  心跳（循环）
  knock.mp3      敲门（短促）
  ding.mp3       提示音（短促）
  static.mp3     静电/雪花（短促）

注意：
· 只在 AUDIO 里“写了文件名”才会去加载文件；文件名留空 '' 就用内置合成音效。
· 文件名写错了或文件不存在，会自动退回合成音效，不会报错、不会没声音。
whisper.mp3