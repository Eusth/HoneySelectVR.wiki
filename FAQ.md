# FAQ

## The colors are too dull!

Open vr_settings.xml and change `<ApplyShaders>` to `true`. This will make sure that all image effects are applied to the VR camera.

## The colors are too strong and blurred!

A) Lower your effect settings in-game and apply them via <kbd>Ctrl</kbd>+<kbd>F5</kbd>

B) Open vr_settings.xml and change `<ApplyShaders>` to `false`. This will make sure that no image effects are applied to the VR camera anymore.

## I don't get enough FPS!

Try lowering your effects settings or disabling them altogether (described above).

## Changes to the effect level don't get applied!

You have to do that manually by either restarting the game or pressing <kbd>Ctrl</kbd>+<kbd>F5</kbd>.

# オナニーマイスターの心得

## 色が薄いんだけど

vr_settings.xmlに`<ApplyShaders>`というタグがあって、これを`true`にするとイメージエフェクトが有効になる

## 色が濃いんだけど、テキストも読みづらい

A) エフェクトレベルを下げ、<kbd>Ctrl</kbd>+<kbd>F5</kbd>で反映させるといいかも

B) vr_settings.xmlに`<ApplyShaders>`というタグがあって、これを`false`にすると全エフェクトが無効になる

## FPSが出ないんだけど

エフェクトレベルを下げて、または`<ApplyShaders>`をfalseにするといいかも。

## エフェクトが反映されないんだけど

エフェクト項目での変更は再起動また<kbd>Ctrl</kbd>+<kbd>F5</kbd>を押すことで反映される。