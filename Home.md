Welcome to the wbai_aphasia wiki!
https://github.com/ShinAsakawa/wbai_aphasia/wiki/
\nocite{SM89}
\section{はじめに}
{\Xerion}とは PMSP96~\citep{PMSP96}で用いられたデータセットの運用を目指した Python ライブラリです。
%
オリジナルデータは URL:\url{http://www.cnbc.cmu.edu/~plaut/xerion/xerion-3.1-nets-share.tar.gz} にあります。すなわち{\Xerion}とは UNIX X window 上で動作するニューラルネットワークシミュレータの ことです。


\subsection{インストール方法}
\url{https:/github.com/ShinAsakawa/wbai_aphasia} からダウンロードしてください。
インストールのオペレーションをいかに示します。

\begin{lstlisting}[language=bash]
git clone https:/github.com/ShinAsakawa/wbai_aphasia
cd wbai_aphasia
python setup.py install
\end{lstlisting}

データディレクトリとして，{\tt datadir} と {\tt pkl\_dir} を指定します。
前者はオリジナルデータの保存場所であり，後者は{\tt pickle} ファイルを保存するディレクトリです。
デフォルトでは {\tt ./data} になっています。

\subsection{簡単な使い方}
必要最低限の使い方を示します。

\begin{lstlisting}[language=python]
import numpy
import wbai_aphasia as handson

from sklearn.neural_network import MLPRegressor

data = handson.xerion()
X = np.asarray(data.input, dtype=np.float32)
y = np.asarray(data.output, dtype=np.float32)

model = MLPRegressor()
model.fit(X,y)
model.score(X,y)
\end{lstlisting}
