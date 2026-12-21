---
title: 加碼：把 usd_chunks 接上 usdview
date: 2026-12-21
---

如果你已經照著[在 Mac 上一步一步裝好 usdview](/guides/2026-12-21-usdview-on-mac/)把 usdview 裝好了，這篇就是獎勵關卡：把 **usd_chunks** 接上去。步驟不多，大概十幾分鐘，而且最後會有一個「一行指令就打開」的小工具。

## usd_chunks 是什麼？

USD 很會記錄「場景現在長什麼樣子」，但不會記錄「這個場景是怎麼做出來的」。[usd_chunks](https://github.com/HuginStudios/usd_chunks) 補上的就是這一層：用節點網路來產生和修改場景，例如引用素材、散布物件、指定材質、跑物理模擬。

幾個重點，用白話說：

- **節點網路存在 USD 檔案本身裡面。** 網路和它做出來的場景一起存在 `.usda` 裡，下次打開，每一步都還能改、能重新計算，不是只能看一個烤死的結果。
- **一個節點就是一個 Chunk**，本質上是一個 Python 檔；一條連接線就是一個 USD connection。原始場景不會被直接改寫，因為每個節點寫進自己的 layer。
- **同一個檔案可以在 usdview、Houdini、Blender 裡打開**，也可以不開任何視窗，直接在終端機用 `usdchunks run` 執行。
- 它附了一整套現成的 Chunk，放在 repo 的 `chunks/` 資料夾。

接上 usdview 之後，usdview 會多出一個 **Chunks** 面板（裡面有 **Graph** 和 **Params** 兩個分頁）和一個 **Chunks** 選單。在 Graph 畫布上按右鍵或按 Tab，就能挑 Chunk 加進場景，改參數時視窗會跟著更新。

> usd_chunks 目前還是 **Alpha** 版本，官方也提醒先不要用在正式製作上。當作好玩的實驗剛剛好。

## 開始之前

確認第一篇的 usdview 可以正常打開。然後啟動虛擬環境：

```bash
source ~/projects/usdview-venv/bin/activate
export PYTHONPATH="$HOME/usd_install/lib/python3.11/site-packages${PYTHONPATH:+:$PYTHONPATH}"
cd ~
python -c "import pxr; print('USD OK')"
```

看到 `USD OK`，代表這個 Python 找得到我們自己編譯的 OpenUSD，可以繼續。

> 為什麼要先 `cd ~`？如果你人在放著 `usd_chunks` 資料夾的目錄裡執行 Python，Python 可能會直接匯入那個資料夾，而不是安裝好的套件，錯誤訊息會變得很奇怪。

## 步驟 1：下載 usd_chunks

```bash
cd ~/projects
git clone https://github.com/HuginStudios/usd_chunks.git
```

## 步驟 2：安裝進虛擬環境（不要加 standalone）

```bash
python -m pip install -e ~/projects/usd_chunks
```

`-e` 是「可編輯安裝」：套件直接連到你下載的資料夾，之後 `git pull` 更新就能生效。

**注意不要加上 `[standalone]`。** 它會順便安裝 pip 版的 `usd-core`，那是另一份 USD，和我們自己編譯的 OpenUSD 同時存在會出問題。usd_chunks 官方文件也特別警告：不要把 `[standalone]` 裝進已經有 USD 的環境。

## 步驟 3：補上 numpy

```bash
python -m pip install numpy
```

usd_chunks 本身只需要很少的套件，但附的 Chunk 裡大約六分之一需要其他套件，大部分是 numpy，例如 Mesh、Scatter Points。少了的話，那些 Chunk 不會出現在選單裡。也可以不安裝，等用到時讓 usd_chunks 跳出詢問再裝。

## 步驟 4：告訴 usdview 外掛在哪裡

usdview 把 usd_chunks 當成一個 USD 外掛載入，所以要告訴它外掛的 `plugInfo.json` 在哪裡。另外把附的 Chunk 資料夾也指出來：

```bash
export PXR_PLUGINPATH_NAME="$HOME/projects/usd_chunks/usd_chunks/hosts/usdview${PXR_PLUGINPATH_NAME:+:$PXR_PLUGINPATH_NAME}"
export USD_CHUNK_DIRS="$HOME/projects/usd_chunks/chunks${USD_CHUNK_DIRS:+:$USD_CHUNK_DIRS}"
```

- `PXR_PLUGINPATH_NAME` 指向放著 `plugInfo.json` 的 `usd_chunks/hosts/usdview` 資料夾。
- `USD_CHUNK_DIRS` 列出要搜尋 Chunk 的資料夾。附的 `chunks/` 本來就會被搜尋，這裡明確寫出來，之後想加自己的 Chunk 資料夾時也比較好擴充。

## 步驟 5：確認外掛有被註冊

```bash
cd ~
python - <<'PY'
import sys
from pxr import Plug, Usd
import usd_chunks

print("Python", sys.version.split()[0])
print("USD", Usd.GetVersion())
print("usd_chunks", usd_chunks.__file__)
names = [p.name for p in Plug.Registry().GetAllPlugins()]
print("plugin found:", "usd_chunks.hosts.usdview" in names)
PY
```

應該會看到 Python `3.11.x`、USD `(0, 26, 11)`、usd_chunks 的路徑，最後一行是：

```text
plugin found: True
```

如果是 `False`，通常是步驟 4 的 `PXR_PLUGINPATH_NAME` 沒設，或路徑打錯。

## 步驟 6：打開 usdview，找到 Chunks 面板

```bash
export PATH="$HOME/usd_install/bin:$PATH"
usdview ~/projects/hello.usda
```

（`hello.usda` 是第一篇做的小場景，換成任何 USD 檔都可以。）

usdview 打開後：

1. 找找看視窗右側的 **Chunks** 面板，裡面有 **Graph** 分頁，旁邊是 **Params** 分頁。如果沒看到，可能是面板被收起來了，或是外掛沒載入（見下方疑難排解）。
2. 上方選單列會多一個 **Chunks** 選單，裡面有 Modules、Import Module、Save Layers、Save Scene、Save ChunkGroup、Layer Stack、Reload Chunks（Shift+R）等項目。
3. 在 Graph 畫布的空白處**按右鍵**（或按 **Tab**），挑一個 Chunk，例如 *Mesh*。
4. 改節點的參數，看看視窗裡的變化。

看到節點出現在畫布上，就代表接好了！

## 最簡單的方法：一個啟動指令

每次都要啟動虛擬環境、設四個環境變數，太累了。實際安裝時做了一個小啟動指令，內容如下：

```bash
mkdir -p ~/.local/bin
cat > ~/.local/bin/usdview-chunks <<'SH'
#!/usr/bin/env bash
set -euo pipefail
source "$HOME/projects/usdview-venv/bin/activate"
export PATH="$HOME/usd_install/bin:$PATH"
export PYTHONPATH="$HOME/usd_install/lib/python3.11/site-packages${PYTHONPATH:+:$PYTHONPATH}"
export PXR_PLUGINPATH_NAME="$HOME/projects/usd_chunks/usd_chunks/hosts/usdview${PXR_PLUGINPATH_NAME:+:$PXR_PLUGINPATH_NAME}"
export USD_CHUNK_DIRS="$HOME/projects/usd_chunks/chunks${USD_CHUNK_DIRS:+:$USD_CHUNK_DIRS}"
exec usdview "$@"
SH
chmod +x ~/.local/bin/usdview-chunks
```

如果 `echo $PATH` 裡沒有 `/.local/bin`，加一行到 `~/.zshrc` 再開新的終端機：

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
```

之後不管開幾個新視窗，都只要一行：

```bash
usdview-chunks ~/projects/hello.usda
```

其他 usdview 參數也會直接傳過去。

## 疑難排解

### 打開了 usdview，卻沒有 Chunks 面板

根據 usd_chunks 官方文件，最常見的原因是 **usd_chunks 裝到了別的 Python**，而且不會有錯誤訊息，面板就是不出現。檢查你是不是用虛擬環境裡的 pip 安裝的：

```bash
source ~/projects/usdview-venv/bin/activate
python -m pip show usd-chunks
```

`Location` 應該在 `~/projects/usdview-venv/...` 底下。用啟動指令 `usdview-chunks` 開啟，也能確保用的是同一個虛擬環境。

另一個可能是 `PXR_PLUGINPATH_NAME` 沒設，用步驟 5 檢查。

### 選單裡少了 Mesh、Scatter 之類的 Chunk

多半是缺 numpy 之類的套件。從終端機啟動 usdview 時，看看終端機裡有沒有提到缺少套件的警告，或回到步驟 3 安裝 numpy。

### `No module named 'usd_chunks'`，或錯誤訊息提到奇怪的名稱

可能是在 `~/projects` 目錄下執行 Python，匯入到了資料夾本身。`cd ~` 再試一次。

## 硬碟空間

usd_chunks 的下載大約 **75 MB**。加上第一篇的約 3.4 GB，全部大約 **3.5 GB**。

## 接下來玩什麼

- [usd_chunks 官方文件](https://huginstudios.github.io/usd_chunks/)有節點圖的操作說明。
- repo 裡的 `examples/` 有現成的網路和腳本，可以打開來拆解看看。
- 想回頭複習安裝，看[在 Mac 上一步一步裝好 usdview](/guides/2026-12-21-usdview-on-mac/)。

玩得開心！

— 惠 💖
