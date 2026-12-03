# PC-Talker

PC-Talker is a Japanese screen reader for Windows developed by Kochi System Development (高知システム開発). It is widely used in Japan, including in schools and workplaces. The current products are PC-Talker Neo and PC-Talker Neo Plus.

## Install

1. [Get PC-Talker from the Kochi System Development website](https://aok-net.sakura.ne.jp/screenreader/). A 90-day trial version is available.
2. PC-Talker runs on the Japanese edition of Windows.

## How to find your version

1. Press `Control+Alt+F12` to open the PC-Talker settings menu
2. Open "ヘルプ" (Help)
3. Choose "バージョン情報" (Version information)
4. The version is listed in the dialog. Close it with `Enter` or `Escape`

## Guides, Documentation, and resources

* [PC-Talker Neo online manual (Japanese)](https://aok-net.sakura.ne.jp/manuals/xml2manual.php?url=https://aok-net.jp/pctalker/manual/manual-index.xml)
* [PC-Talker product page (Japanese)](https://aok-net.sakura.ne.jp/screenreader/)
* [Kochi System Development support contact (Japanese)](https://aok-net.sakura.ne.jp/service/contact.php)

## Modes

PC-Talker does not have separate browse and focus modes like NVDA or JAWS.

* Virtual cursor: On web pages, PC-Talker reads with a virtual cursor that also moves keyboard focus, so `Tab`, `Enter` and `Space` act on the item under it. By default the virtual cursor moves with `Control` + arrow keys. If the "Use direct operation keys" (ダイレクト操作キーを使用する) setting in "Web browser settings" (Webブラウザーの設定) of the settings menu is on, the arrow keys without `Control` move it instead.
* Navigation Key Mode: Single-letter navigation keys (such as `h` for headings and `f` for form fields) work while Navigation Key Mode is on. It is on in every newly opened browser window, and can be turned on or off for that window with `Control+Space`.
* Edit box protection: In Chrome and Edge, if the "Protect edit boxes (edit in a separate window)" (エディットを保護する（別画面から入力操作する）) setting in "Web browser settings" (Webブラウザーの設定) is on, you need to press `Enter` or `F2` before typing into an edit box. This opens a separate edit window. `Enter` confirms the text and `Escape` cancels. Clicking an edit box with the mouse temporarily turns the protection off.
