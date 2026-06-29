# 左右反転画像生成プログラム flip.py

## 1. 概要

引数で指定した画像を左右反転する画像を作成するPython3プログラムです。

---

## 2. ソースコード

```python
from PIL import Image
import sys

# コマンドライン引数から入力画像と出力画像のファイル名を取得
input_image = sys.argv[1]
output_image = sys.argv[2]

# 画像の読み込み
img = Image.open(input_image)

# 画像を左右反転
img_flip = img.transpose(Image.FLIP_LEFT_RIGHT)

# 画像を保存
img_flip.save(output_image)
```

---

## 3. 使い方

### 3.1 実行例

コマンドラインで次のように実行します。

```bash
python3 flip.py input.jpg output.jpg
```

### 3.2 出力結果

入力画像と出力画像を次の表に示します。

| 入力画像（input.jpg） | 出力画像（output.jpg） |
|:---------------------:|:----------------------:|
| <img src="https://github.com/user-attachments/assets/d6619db1-67ab-470e-81be-ab0fd3ee35fa" width="300"> | <img src="https://github.com/user-attachments/assets/85cb2842-1b1f-45c6-bf3a-674c0a14bda9" width="300"> |

## 4. 補足

- 入力画像はコマンドライン引数で指定します。
- 出力画像は左右反転された画像として保存されます。
- 実行には Pillow ライブラリが必要です。

インストールしていない場合は、次のコマンドでインストールしてください。

```bash
pip install pillow
```

---

以上
