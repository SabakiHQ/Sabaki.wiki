> This article applies to Sabaki v0.12.3 or later.

Some Go players are quite picky when it comes to stones and board textures. I'm not saying Sabaki's textures look the best or are realistic, but I daresay they're quite good. However, if you really have to, you can actually change the stone images.

## Change stone images

1. Determine where Sabaki saves its settings.
   * `%APPDATA%\Sabaki` on Windows
   * `$XDG_CONFIG_HOME/Sabaki` or `~/.config/Sabaki` on Linux
   * `~/Library/Application Support/Sabaki` on OS X
2. Open `settings.json` and look for the following keys:
   * White stone image: `board.stone_image_-1`
   * Black stone image: `board.stone_image_1`
3. Change the values to the relative paths of your favorite stone images.

## Remarks

* You have to escape some characters, particularly backslashes, in JSON manner.
* Your changes will not be reverted with an update, but I can't guarantee it will stay pretty.
* Usually you don't have to touch `board.stone_image_0`, unless you want to show something at empty intersections.
* Go ahead and play one color Go by setting both `board.stone_image_-1` and `board.stone_image_1` to the same file.