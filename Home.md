## 始めに
 - 気がついたことをカリカリ書いていきましょう
 - 段落分けだけ気をつけてください．大枠→小枠の関係性を注意．<br>関係ない話題がまじると可読性が一気に落ちます

## 無線LAN・ネットワークインターフェース関係

### QCA6174のドライバに含まれる bug とこれに対する対処法
  - 症状 
    Ubuntu-Linux 14.04なんかでQualcomm Atheros QCA6174 が認識されない 
  - 所見
    /var/log/syslog 内のエラーメッセージにath10k_pci系列の記載が増える 
    特に initialize fail が顕著 
    異様なほどネットワークインターフェースの立ち上がりが遅くなる.NetworkManagerからの操作を受け付けない
  - 対処 
    https://github.com/kvalo/ath10k-firmware からダウンロードしてきたQCA6174をそのまま貼り付ける.<br>
    **そののち,hw2.1内にある旧バージョンのドライバ(firmware-5.bin)を最新のドライバ(firmware-5.bin.SW_ﾎﾆｬﾗﾗ)で置換する.**<br>
    のちに ath10k_pci　カーネルドライバをrmmodしてmodprobeする
  - 参考
    https://askubuntu.com/questions/607707/ath10k-installation/691563