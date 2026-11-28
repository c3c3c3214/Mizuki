---
title: "生化危机——爆发夜"
published: 2026-11-13
---

<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/artplayer/dist/artplayer.css">
<script src="https://cdn.jsdelivr.net/npm/artplayer/dist/artplayer.js"></script>

<style>
*{margin:0;padding:0;box-sizing:border-box}
body{background:#0d0d0d;color:#eee;font-family:system-ui,sans-serif;padding:16px;max-width:1100px;margin:0 auto}
.art-box{width:100%;height:560px;border-radius:8px;overflow:hidden;background:#000;}
.title{font-size:22px;margin-bottom:14px;color:#f088b8;text-align:center;}
.bottom-ad{margin-top:24px;padding:16px;border:1px dashed #444;border-radius:6px;color:#ffb766;line-height:1.8;font-size:15px}
</style>

<div class="title">🎬 生化危机——爆发夜</div>
<div class="art-box" id="videoPlayer"></div>

<!-- 底部广告 -->
<div class="bottom-ad">
网站制作教学 50元<br>
至尊套餐：域名+托管—无需其余消费 100元<br>
定制网站 — 300元<br>
请联系管理员：咸鱼上搜索CC33
破解版软件，系统，4k，蓝光，音乐，演唱会，单机游戏，电子书，漫画，女优，成人，少量暗网网址，其它   50TB资源任您挑选---3D打印定制，性价比高，量大特惠<br>
定制网站 — 300元<br>
电影200元一部4k原片，帮你发布成为网页可下载<br>
终身会员：全网资源离线下载 影视雷达+飞牛观看+资源搜索---1399元<br>---

<div class="heart"></div>
<style>
.heart {
  width: 20px;
  height: 20px;
  background: red;
  transform: rotate(-45deg);
  position: relative;
  animation: beat 1s infinite;
}
.heart::before,.heart::after{
  content:"";
  width:20px;height:20px;background:red;border-radius:50%;
  position:absolute;
}
.heart::before{top:-10px;left:0;}
.heart::after{top:0;right:-10px;}
@keyframes beat{
  0%,100%{transform: rotate(-45deg) scale(1);}
  50%{transform: rotate(-45deg) scale(1.1);}
}
</style>



<div class="bottom-ad">
祝好各位，爱你哟！嘿嘿<br>

<script>
const videoUrl = "https://pub-4f5a7f3da62e42ca96c7e87fd47cffe9.r2.dev/video/biohazard-2026-1080p.mp4";

new Artplayer({
    container: "#videoPlayer",
    url: videoUrl,
    title: "生化危机——爆发夜",
    isAutoSize: true,
    playbackRate: true,
    theme: "#23ade5",
    setting: true,
    hotkey: true,
    fullscreen: true,
    fullscreenWeb: true,
    screenshot: true,
    controls: [
        {
            name: "download",
            index: 11,
            position: "right",
            html: '<svg viewBox="0 0 24 24" width="18" height="18" fill="currentColor"><path d="M12 3v10.6l3.3-3.3 1.4 1.4-5.7 5.7-5.7-5.7 1.4-1.4L10 13.6V3h2zM4 19h16v2H4v-2z"/></svg>',
            tooltip: "下载视频",
            click: async function () {
                try {
                    const res = await fetch(videoUrl);
                    const blob = await res.blob();
                    const blobUrl = URL.createObjectURL(blob);
                    const a = document.createElement("a");
                    a.href = blobUrl;
                    a.download = "生化危机——爆发夜.mp4";
                    document.body.appendChild(a);
                    a.click();
                    a.remove();
                    URL.revokeObjectURL(blobUrl);
                } catch (e) {
                    // R2 没开 CORS 时的兜底：新标签页打开，右键另存
                    window.open(videoUrl, "_blank");
                }
            }
        }
    ]
});
</script>

****
