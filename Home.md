Welcome to the wbai_aphasia wiki!
https://github.com/ShinAsakawa/wbai_aphasia/wiki/

<!--\nocite{SM89}-->

# はじめに
**Xerion** とは PMSP96~\citep{PMSP96}で用いられたデータセットの運用を目指した __Python__  **ライブラリ**です。

オリジナルデータは URL:[http://www.cnbc.cmu.edu/~plaut/xerion/xerion-3.1-nets-share.tar.gz](http://www.cnbc.cmu.edu/~plaut/xerion/xerion-3.1-nets-share.tar.gz) にあります。
すなわち **Xerion** とは UNIX X window 上で動作するニューラルネットワークシミュレータのことです。

## インストール方法
URL:[https:/github.com/ShinAsakawa/wbai_aphasia](https:/github.com/ShinAsakawa/wbai_aphasia) からダウンロードしてください。
インストールのオペレーションを以下に示します。

```python
git clone https:/github.com/ShinAsakawa/wbai_aphasia
cd wbai_aphasia
python setup.py install
```
データディレクトリとして，{\tt datadir} と {\tt pkl\_dir} を指定します。
前者はオリジナルデータの保存場所であり，後者は{\tt pickle} ファイルを保存するディレクトリです。
フォルトでは {\tt ./data} になっています。

## 簡単な使い方
必要最低限の使い方を示します。

```python
import numpy
import wbai_aphasia as handson

from sklearn.neural_network import MLPRegressor

data = handson.xerion()
X = np.asarray(data.input, dtype=np.float32)
y = np.asarray(data.output, dtype=np.float32)

model = MLPRegressor()
model.fit(X,y)
model.score(X,y)
```
