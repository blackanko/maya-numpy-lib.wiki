Numpy for Maya

・コマンドプロンプトを開いて、任意のフォルダで下記コマンドを実行して、get-pip.pyをダウンロードする

`curl https://bootstrap.pypa.io/pip/2.7/get-pip.py -o get-pip.py`


・get-pip.pyファイルを下記Mayaのbinフォルダに入れる。

例：C:\Program Files\Autodesk\Maya2018\bin


・コマンドプロンプトでbinフォルダに移動

`cd C:\Program Files\Autodesk\Maya2018\bin`


・下記コマンドを実行する

`mayapy.exe get-pip.py​`
`mayapy.exe -m pip install wheel​`

・すでにnumpyがインストールされた場合、一回アンインストールする必要があります。

`mayapy.exe -m pip uninstall numpy`

・numpyインストールコマンドを実行する

`mayapy.exe -m pip install -i https://pypi.anaconda.org/carlkl/simple numpy`

・Maya再起動して、import numpyを実行して、問題ないかどうかを確認

