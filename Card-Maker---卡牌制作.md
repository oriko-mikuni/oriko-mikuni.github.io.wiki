# Card Maker / 卡牌制作

## put icons in your card text / 将图标放入卡牌文本
You can put icons in your effect text, development cost text, and scoring text. / 你可以往效果文本、发展费用文本和计分文本中添加图标。

To do this, copy the corresponding code to the text. / 只需要复制对应的代码到目标文本。

For example, copy `{population}` to the text where you want to insert <img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/resource/population.svg" width="16"> icon. / 例如，你可以复制`{population}`到你想要插入<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/resource/population.svg" height="16">图标的文本。

### Currently supported Icon / 当前支持的图标

|`{pinned}`|`{tradeRoute}`|`{attack}`|`{powerA}`|`{powerB}`|
|---|---|---|---|---|
|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/header_icon/pinned.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/header_icon/tradeRoute.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/header_icon/attack.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/header_icon/powerA.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/header_icon/powerB.png" height="20">|

|`{in-play}`|`{nation}`|`{accession}`|`{development}`|`{supply}`|`{chaos}`|
|---|---|---|---|---|---|
|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/starting_location/InPlay.svg" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/starting_location/Nation.svg" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/starting_location/Accession.svg" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/starting_location/Development.svg" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/starting_location/Supply.svg" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/starting_location/Chaos.svg" height="20">|

|`{barbarian}`|`{empire}`|`{isle-bound}`|`{voyaging}`|`{corrupted}`|`{summoned}`|
|---|---|---|---|---|---|
|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/state_symbol/barbarian.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/state_symbol/empire.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/state_symbol/isle_bound.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/state_symbol/voyaging.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/state_symbol/corrupted.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/state_symbol/summoned.png" height="20">|

|`{power}`|`{fame}`|`{uncivilised}`|`{civilised}`|`{region}`|`{tributary}`|`{unrest}`|`{trade-route}`|`{gadget}`|
|---|---|---|---|---|---|---|---|---|
|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/suit_icon/powerR.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/suit_icon/fameR.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/suit_icon/uncivilisedR.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/suit_icon/civilisedR.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/suit_icon/regionR.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/suit_icon/tributaryR.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/suit_icon/unrestR.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/suit_icon/trade_routeR.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/suit_icon/gadgetR.png" height="20">|

|`{city}`|`{knight}`|`{mask}`|`{merchant}`|`{metropolis}`|`{miracle}`|`{scroll}`|`{fertile}`|`{hunt}`|`{ocean}`|`{production}`|`{river}`|
|---|---|---|---|---|---|---|---|---|---|---|---|
|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/card_type_icon/cityR.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/card_type_icon/knightR.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/card_type_icon/maskR.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/card_type_icon/merchantR.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/card_type_icon/metropolisR.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/card_type_icon/miracleR.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/card_type_icon/scrollR.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/card_type_icon/fertileR.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/card_type_icon/huntR.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/card_type_icon/oceanR.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/card_type_icon/productionR.png" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/card_type_icon/riverR.png" height="20">|

|`{material}`|`{population}`|`{progress}`|`{goods}`|`{action}`|`{exhaust}`|
|---|---|---|---|---|---|
|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/resource/material.svg" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/resource/population.svg" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/resource/progress.svg" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/resource/goods.svg" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/resource/action.svg" height="20">|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/resource/exhaust.svg" height="20">|

|`{variable}`|
|---|
|<img src="https://github.com/oriko-mikuni/oriko-mikuni.github.io/raw/main/public/vp_icon/victory_point_variable.svg" height="20">|
