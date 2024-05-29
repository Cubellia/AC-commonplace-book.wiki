# Pixel Perfection

For window settings, set stretch mode to canvas_items, and make the scale mode integer. Then you can turn on the advance settings and override the window size for a bigger picture.

If you want to apply something like a CRT filter, you need to instead make the window size a few times larger than the "true" resolution, and use a viewport at that "true" resolution. Then in the main scene, you apply the filter to the viewport output texture.

## Common pixel resolutions

![](https://media.discordapp.net/attachments/698603150365556779/1216806894132527144/image.png?ex=66576c3a&is=66561aba&hm=b3f7a9516e92aeca85297803f4a9ad062e38b4e8a90977ddd171d887fbf5ddae&=&format=webp&quality=lossless&width=1087&height=736)
Be wary of resolution on modern PCs. GMTK made his game at 720p (1280 x 720) and had to redesign it because most monitors use 1080p; which can't be scaled up to cleanly from 720 because it's 1.5x.
Instead, try scaling down:
* 360p ( **640 x 360** )is an ideal solution because at 2x it's 720 and at 3x it's 1080. It may sound brutal, but Celeste was actually half that at 180p. Iconoclasts is a beautiful game at 360p.
* Many indie games use 240p (320 x 240). Gungeon, Shovel Knight, Sonic Mania, Undertale. Unsure what the reason is.
* GBA: 240 x 160
* GB: 160 x 144 (10:9)

