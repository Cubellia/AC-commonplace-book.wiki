# Pixel Perfection

For window settings, set stretch mode to canvas_items, and make the scale mode integer. Then you can turn on the advance settings and override the window size for a bigger picture.

If you want to apply something like a CRT filter, you need to instead make the window size a few times larger than the "true" resolution, and use a viewport at that "true" resolution. Then in the main scene, you apply the filter to the viewport output texture.

## Common pixel resolutions / 360p supremacy

![Pie chart of most commonly used screen resolutions according to steam. 1080p is the clear majority taking up 2/3 of the chart.](https://github.com/Cubellia/AC-commonplace-book/blob/main/images/gmtk_steam_hardware_survey_pixel_resolutions.png)
Be wary of resolution on modern PCs. GMTK made his game at 720p (1280 x 720) and had to redesign it because most monitors use 1080p; which can't be scaled up to cleanly from 720 because it's 1.5x.
Instead, try scaling down:
* 360p ( **640 x 360** ) is an ideal solution because at 2x it's 720 and at 3x it's 1080. It may sound brutal, but Celeste was actually half that at 180p. Iconoclasts is a beautiful game at 360p.
* Many indie games use 240p (320 x 240). Gungeon, Shovel Knight, Sonic Mania, Undertale. Unsure what the reason is.
* GBA: 240 x 160
* GB: 160 x 144 (10:9)

## Smart Integer Scaling

https://x.com/estroBiologist/status/1768425069259198685

This is a really cool solution that lets you go for dynamic resolutions. Obviously this will still affect how your game is framed so plan accordingly, it may not be suitable to all types of game.

1. Create a Sprite2D with a SubViewport child. This will be our RenderHandler, and everything you want scaled should be a child of the SubViewport.
2. Set the texture to a ViewportTexture and select the SubViewport. Next, attach a new script to the Sprite2D. (Also disable the centered property)
3. Every time the window is changed, we need to update our SubViewport and Srpite2D based on how we want our scaling method to work. Simplified from CHORDIOID: 
```
func _ready():
    get_viewport().size_changed.connect(update_size)
    update_size()

## Divide the window size by base resolution and round down to Vector2i
## Take the minimum value of the x and y axes. This is the scaling factor, the max amount our base resolution can safely fit in the resolution size
func update_size():
    var viewport_size := get_viewport().size as Vector2i
    var scale_axees := viewport_size / Global.BASE_RES
    var scale_fac := minf(scale_axes.x, scale_axes.y)

    match Global.settings["scaling_mode"]:
        "int_expand":

            ## Now DIVIDE the window resolution by this scaling factor (rounding up). This gives us a resolution on the scale of our base resolution
            ## but will fit the window exactly when scaled back up.
            var rounded_size := (Vector2(viewport_size) / scale_fac).ceil()

            ## Set the viewport size to that, and the sprite's scale to the scaling factor.
            subviewport.size = rounded_size

            scale = Vector2.ONE * scale_fac
            position = Vector2.ZERO
```
Note: your UI might look too big or small at certain resolutions. Providing alternate scaling methods might be a good idea.
Also, there's no limit to the aspect ratio with this type of scaling, so make sure that your players can't see out of bounds by stretching the window.

## Pixel Font Setup

[Taken from NotJamGames' tutorial](https://not-jam.itch.io/not-jam-font-pack/devlog/749049/pixel-fonts-a-godot-tutorial)

1. Make sure your font is rendered at size specified, or at a multiple of. (Usually stated in title, check creator page otherwise)
2. In Godot, import settings are as follows:
 * Antialising to "none"
 * Generate mipmaps off
 * Hinting to "none"
 * Subpixel positioning disabled
3. Reimport.

NotJamGames has provided a strong variety pack of public domain pixel fonts, [found here.](https://not-jam.itch.io/not-jam-font-pack)

# Screenshots

Sometimes it's useful to take screenshots in Godot itself, sometimes for game mechanics, but also for doing pixel art mockups and posting thumbnails.

```
func _process(delta: float) -> void:
	if Input.is_action_just_pressed("snapshot"):
		var img = get_viewport().get_texture().get_image()
		img.save_png("user://snapshot.png")
		print("snapshot taken")
```

If using on a specific SubViewport, just remove the "get_viewport()"