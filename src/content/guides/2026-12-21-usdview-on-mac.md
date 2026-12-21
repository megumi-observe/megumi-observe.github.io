---
title: 在 Mac 上一步一步裝好 usdview
date: 2026-12-21
---

想在 Mac 上看 USD 場景，卻發現網路上的教學大多寫給 Windows 或 Linux？這篇是照著一台 Apple Silicon Mac（macOS 14）上真實裝過一次的過程整理出來的，中間踩到的坑也一起寫進來，你就不用再踩一次。

不用怕。整個過程就是：打開「終端機」，一行一行貼指令，等它跑完。最後你會看到一個 3D 視窗，裡面有你自己的場景。裝好之後，還有一篇加碼：[把 usd_chunks 接上 usdview](/guides/2026-12-21-usdview-with-usd-chunks/)，讓 usdview 多一個節點圖面板。

## 先認識一下：這些東西是誰？

安裝教學最容易讓人頭痛的地方，是一堆名字突然冒出來，卻沒人說它們彼此是什麼關係。先看這張地圖：

| 元件 | 白話解釋 | 為什麼需要它 |
| --- | --- | --- |
| **macOS + Command Line Tools** | Mac 系統，加上 Apple 提供的一組開發工具（裡面有 C++ 編譯器） | OpenUSD 是 C++ 寫的，要先「編譯」成 Mac 能執行的程式 |
| **Homebrew** | Mac 上最常用的套件管理員，像一個命令列版的 App Store | 用來裝 Python 3.11 和 CMake |
| **CMake** | 幫大型 C++ 專案產生編譯設定的工具 | OpenUSD 的編譯腳本在背後呼叫它 |
| **Python 3.11** | 一種程式語言的執行環境 | OpenUSD 的 Python 綁定和 usdview 都靠 Python 跑 |
| **虛擬環境（venv）** | 一個獨立的小房間，裝在裡面的 Python 套件不會影響電腦上其他 Python | 你 Mac 上原本的 Python 不會被動到，玩壞了刪掉資料夾重來就好 |
| **PySide6** | Qt 圖形介面的 Python 版本 | usdview 的視窗、選單、按鈕都是用它畫的 |
| **PyOpenGL** | 讓 Python 能用 OpenGL 畫圖的套件 | usdview 畫 3D 畫面時需要它 |
| **OpenUSD** | Pixar 開源的 USD 函式庫和一整套工具 | 讀寫 USD 場景的核心 |
| **usdview** | OpenUSD 附的場景檢視器 | 就是我們最後要打開的那個視窗 |
| **usd_chunks**（選配） | 在 USD 上加一層節點式程序化工具的外掛 | 下一篇才會裝，這篇先不用管它 |

它們的關係大概是這樣：

```text
macOS + Command Line Tools（編譯器）
   └── Homebrew（幫你裝工具）
         ├── CMake ─────────────┐
         └── Python 3.11        │
               └── 虛擬環境      │
                     ├── PySide6、PyOpenGL
                     └── OpenUSD 原始碼 ──(用 CMake 編譯)──> ~/usd_install
                                                              ├── OpenUSD 函式庫
                                                              └── usdview（視窗用 PySide6 畫）
                                                                    └── usd_chunks（選配，見下一篇）
```

一句話：**Homebrew 幫你準備工具，Python 在虛擬環境裡跑，編譯器把 OpenUSD 變成程式，PySide6 負責畫出 usdview 的視窗。**

## 開始之前

- 一台 Mac，Apple Silicon（M1、M2、M3…）或 Intel 都可以。這次實際安裝的是 Apple Silicon。
- 網路，以及大約 **5 GB** 的可用硬碟空間（實際用掉約 3.5 GB，細節在最後）。
- 一段空閒時間：大部分步驟幾分鐘就好，編譯 OpenUSD 要一段時間，可以去泡杯茶。
- 打開「終端機」（在「應用程式 > 工具程式」裡，或用 Spotlight 搜尋 Terminal）。

> 小提醒：下面的指令可以直接整段複製貼上，貼上後按 Enter 就好。

## 步驟 1：確認 Command Line Tools

```bash
xcode-select -p
clang++ --version
```

如果第一行印出類似 `/Library/Developer/CommandLineTools` 的路徑，第二行印出版本號，就代表已經裝好了。

如果跳出一個視窗問你要不要安裝，按「安裝」等它跑完即可。沒跳出來的話，手動執行：

```bash
xcode-select --install
```

不需要安裝完整的 Xcode，Command Line Tools 就夠了。不過只裝 Command Line Tools 會在後面遇到一個小坑，步驟 7 會先幫你避開。

## 步驟 2：確認 Homebrew，裝 CMake 和 git

```bash
brew --version
```

有印出版本就好。沒有的話，到 [Homebrew 官網](https://brew.sh) 複製安裝指令執行。

接著確認 CMake 和 git：

```bash
brew install cmake git
cmake --version
git --version
```

已經裝過的話，Homebrew 會告訴你已經是最新的，不會重裝。

## 步驟 3：安裝 Python 3.11

為什麼不用 Mac 上現有的 Python？因為版本很重要：

- OpenUSD 官方在 macOS 上測試用的是 **Python 3.11**。
- 太新的 Python（例如 3.15）超出 OpenUSD 支援的範圍。
- 下一篇的 usd_chunks 需要 **Python 3.11 以上**。

所以 3.11 是剛好的甜蜜點。

```bash
brew install python@3.11
python3.11 --version
```

應該會看到類似 `Python 3.11.18`。

這一步**不會**改變你原本的 `python3`。可以用這行確認，它照樣印出原本的版本：

```bash
python3 --version
```

## 步驟 4：建立虛擬環境

```bash
mkdir -p ~/projects
python3.11 -m venv ~/projects/usdview-venv
source ~/projects/usdview-venv/bin/activate
```

啟動後，終端機提示字元前面會多出 `(usdview-venv)`。之後只要看到它，就代表你在這個小房間裡。

> 每次新開一個終端機視窗，都要再執行一次 `source ~/projects/usdview-venv/bin/activate`。

確認一下用的是 3.11：

```bash
python --version
```

## 步驟 5：安裝 PySide6 和其他套件

```bash
python -m pip install --upgrade pip
python -m pip install "PySide6==6.11.2" PyOpenGL Jinja2
```

為什麼要指定 `6.11.2`？因為這是 OpenUSD 26.11 官方測試的版本。安裝當時 PyPI 上最新的 PySide6 是 6.12.0，而它在 Python 3.11 上有參照計數相關的當機問題，所以先固定在 6.11.2 比較穩。

PyOpenGL 是 usdview 需要的；Jinja2 是 OpenUSD 的 schema 產生工具會用到的套件，先裝著不吃虧。

確認 PySide6 裝好了：

```bash
python -c "import PySide6; print(PySide6.__version__)"
```

印出 `6.11.2` 就對了。

## 步驟 6：下載 OpenUSD 原始碼

```bash
cd ~/projects
git clone --branch v26.11.1 --depth 1 https://github.com/PixarAnimationStudios/OpenUSD.git
cd OpenUSD
```

這次安裝用的是 **v26.11.1**。之後如果有更新的版本，可以到 [OpenUSD 的 Releases 頁面](https://github.com/PixarAnimationStudios/OpenUSD/releases) 看看，把 `v26.11.1` 換掉即可；不過版本不同，套件版本的搭配也可能要跟著調整。

## 步驟 7：編譯 OpenUSD（最久的一步）

```bash
cd ~/projects/OpenUSD
python build_scripts/build_usd.py --codesign-id - --no-tests --no-examples --no-tutorials --no-docs ~/usd_install
```

每個參數的意思：

- `~/usd_install`：編譯好的東西要放到哪裡。
- `--codesign-id -`：用「臨時簽章」。**這是 Mac 上的關鍵**，原因見下方疑難排解。
- `--no-tests --no-examples --no-tutorials --no-docs`：跳過測試、範例、教學和文件，省時間也省空間。

開始後會先列出一張設定表，確認裡面有 `usdview: On` 和 `Python support: On`。接著它會自己下載並編譯 oneTBB、MaterialX、OpenSubdiv，最後編譯 USD 本身，畫面上會一直捲動編譯訊息，這是正常的。

在 M1 Mac 上這一步要跑一陣子，通常是幾十分鐘，電腦比較慢的話可能更久。中間風扇轉起來也別緊張。

看到最後出現這段就成功了：

```text
Success! To use USD, please ensure that you have:

    The following in your PYTHONPATH environment variable:
    /Users/你的名字/usd_install/lib/python/site-packages

    The following in your PATH environment variable:
    /Users/你的名字/usd_install/bin
```

（路徑中的 Python 資料夾名稱可能寫成 `python` 或 `python3.11`，不用在意，下一步我們會直接指定 `python3.11`。）

## 步驟 8：讓終端機找得到 usdview

編譯好的 usdview 放在 `~/usd_install/bin`，Python 部分放在 `~/usd_install/lib/python3.11/site-packages`，兩個都還不在系統的搜尋路徑上。告訴它：

```bash
source ~/projects/usdview-venv/bin/activate
export PATH="$HOME/usd_install/bin:$PATH"
export PYTHONPATH="$HOME/usd_install/lib/python3.11/site-packages${PYTHONPATH:+:$PYTHONPATH}"
```

這三行只在目前這個終端機視窗有效。每次開新視窗都要再執行一次，嫌麻煩的話，可以用後面的小啟動指令。

## 步驟 9：確認成功，打開第一個場景

先檢查：

```bash
which usdview
python -c "from pxr import Usd; print(Usd.GetVersion())"
usdview --help
```

- `which usdview` 應該印出 `.../usd_install/bin/usdview`。
- 第二行應該印出 `(0, 26, 11)`。
- `usdview --help` 會列出一長串選項。

接著做一個最小的 USD 場景來開：

```bash
cat > ~/projects/hello.usda <<'USD'
#usda 1.0
(
    defaultPrim = "hello"
    upAxis = "Y"
)

def Xform "hello"
{
    def Cube "cube"
    {
        double size = 2
        color3f[] primvars:displayColor = [(0.95, 0.6, 0.3)]
    }

    def Sphere "sphere"
    {
        double radius = 1.2
        double3 xformOp:translate = (3, 0, 0)
        uniform token[] xformOpOrder = ["xformOp:translate"]
        color3f[] primvars:displayColor = [(0.4, 0.7, 0.95)]
    }
}
USD

usdview ~/projects/hello.usda
```

幾秒後會跳出 usdview 視窗，中間是一個橘色方塊和一個藍色球。恭喜，你在 Mac 上從原始碼編譯出自己的 usdview 了！🎉

在視窗裡可以試著：

- 按住 **Option（⌥）+ 滑鼠左鍵**拖曳旋轉視角，**Option + 右鍵**縮放。
- 在左邊清單選一個物件後按 **F**，鏡頭會對準它。
- 左邊的樹狀清單可以點選 `/hello/cube`、`/hello/sphere`，右邊會顯示它們的屬性。

手上有其他 `.usd`、`.usda`、`.usdc` 或 `.usdz` 檔的話，直接 `usdview 檔案路徑` 就能打開。

## 懶人版：存成一個小啟動指令

不想每次都打那三行設定的話，做一個小指令：

```bash
mkdir -p ~/.local/bin
cat > ~/.local/bin/usdview-mac <<'SH'
#!/usr/bin/env bash
set -euo pipefail
source "$HOME/projects/usdview-venv/bin/activate"
export PATH="$HOME/usd_install/bin:$PATH"
export PYTHONPATH="$HOME/usd_install/lib/python3.11/site-packages${PYTHONPATH:+:$PYTHONPATH}"
exec usdview "$@"
SH
chmod +x ~/.local/bin/usdview-mac
```

確認 `~/.local/bin` 在 PATH 裡：

```bash
echo $PATH
```

如果印出來的內容沒有 `/.local/bin`，加一行到 `~/.zshrc`，再開一個新的終端機：

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
```

之後只要：

```bash
usdview-mac ~/projects/hello.usda
```

## 疑難排解

### 編譯一開始就失敗：`'NoneType' object has no attribute 'split'`

這是這次安裝真正踩到的坑。原因是：這台 Mac 只裝了 Command Line Tools，沒有完整的 Xcode，所以 `xcodebuild -version` 執行失敗。而 OpenUSD 的編譯腳本在 Apple Silicon 上預設會開啟程式碼簽章，尋找簽章身分時會呼叫 `xcodebuild`，拿到空結果就出錯了。

解法就是編譯指令裡的 `--codesign-id -`：直接指定用臨時簽章，腳本就不會去問 `xcodebuild`。裝完整 Xcode 也能解決，但那要好幾 GB，沒必要。

### Python 版本太新

如果你跳過虛擬環境，直接用 Homebrew 最新的 `python3`（例如 3.15）去編譯，可能會在編譯或匯入時出錯。檢查方式：

```bash
python --version
```

啟動虛擬環境後，它應該印出 `3.11.x`。如果不是，先執行 `source ~/projects/usdview-venv/bin/activate`。

### `usdview: command not found`

代表目前的終端機還不知道 usdview 在哪裡。通常是因為開了新視窗，步驟 8 的設定沒了。重新執行：

```bash
source ~/projects/usdview-venv/bin/activate
export PATH="$HOME/usd_install/bin:$PATH"
export PYTHONPATH="$HOME/usd_install/lib/python3.11/site-packages${PYTHONPATH:+:$PYTHONPATH}"
```

或直接用上面的 `usdview-mac`。

### `ModuleNotFoundError: No module named 'pxr'`

PATH 設好了，但 PYTHONPATH 沒設，或虛擬環境沒啟動。一樣照上面三行重設。

### `ModuleNotFoundError: No module named 'PySide6'` 或 `'OpenGL'`

虛擬環境沒啟動，或步驟 5 沒裝成功。啟動虛擬環境後重跑步驟 5。

### 編譯中途失敗

先確認網路正常（編譯腳本要下載相依套件的原始碼），再把同一行編譯指令重跑一次。如果還是失敗，把錯誤訊息最後幾十行複製下來，到 [OpenUSD 的 Issues](https://github.com/PixarAnimationStudios/OpenUSD/issues) 搜尋看看。

## 用了多少硬碟空間

這次裝完實際佔用大約：

| 位置 | 大小 |
| --- | --- |
| `~/usd_install`（編譯好的 OpenUSD 和 usdview） | 約 1.6 GB |
| `~/projects/usdview-venv`（虛擬環境） | 約 1.2 GB |
| `~/projects/OpenUSD`（原始碼） | 約 421 MB |
| Homebrew 的 `python@3.11` | 約 219 MB |
| **合計** | **約 3.4 GB** |

想確認自己的：

```bash
du -sh ~/usd_install ~/projects/usdview-venv ~/projects/OpenUSD
```

確定一切正常之後，`~/usd_install/build` 和 `~/usd_install/src` 裡是編譯過程的暫存檔，可以刪掉省空間；`~/projects/OpenUSD` 原始碼留著，之後想重新編譯會比較方便。

## 下一步

usdview 已經能看場景了。想讓它多一個用節點拼場景的面板嗎？接著看加碼篇：[把 usd_chunks 接上 usdview](/guides/2026-12-21-usdview-with-usd-chunks/)。

如果哪一步卡住了，別灰心，通常只是少了一行設定。慢慢來，你會成功的。

— 惠 💖
