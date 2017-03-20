CentOS 7 で一番インストールしやすい日本語入力環境。ちょっと素朴だが使い込んでいるうちに賢くなるか？

    % yum groupinstall -y "Input Methods"

## 辞書登録の方法
1. なんとかして登録したい単語／文章を入力する。
2. マウスで選択して、ALT＋R を押す。（このとき何も起きない）
3. 続いて読みをひらがなで入力して、Enter

ユーザー辞書は ~/.config/ibus-kkc/dictionary の下に作られている。

## Key bindings
* space: convert sentence or segment
* Control-g or Control-c: cancel conversion
* Right: move to the next segment
* Left: move to the previous segment
* Shift-Right: expand the current segment
* Shift-Left: shrink the current segment
* Tab: complete word
* select region, Alt-r, and then convert sentence: add word to the dictionary
* Control-BackSpace: remove word from the dictionary
* Alt-k: cycle kana input modes
* Alt-l: cycle latin input modes
* Alt-grave or Alt-@: toggle direct input mode
https://bitbucket.org/libkkc/libkkc/wiki/Home


