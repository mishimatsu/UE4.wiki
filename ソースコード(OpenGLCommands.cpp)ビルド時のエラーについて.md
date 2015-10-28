Engine\Source\Runtime\OpenGLDrv\Private\OpenGLCommands.cpp 2802行目あたり、#if PLATFORM_MAC #endifで、エラーになる。<br>
しばらく、このビルドエラーに悩まされていたのだが、原因が判明。<br>
<br>
<br>
このファイルは、UTF-8、改行コードがUnix(LF)になっている。<br>
他のファイルは、SJIS、改行コードUnix(LF)。<br>
<br>
UTF-8をSJISに変更するか、改行コードをCR+LFに変更することで回避することが可能。<br>
<br>
<br>
どうやらUTF-8、LFの組み合わせの場合に、Visual Studio 2013のプリプロセッサーに問題があり、コードの一部を削除してしまうようだ。