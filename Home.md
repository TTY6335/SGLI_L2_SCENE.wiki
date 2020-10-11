Welcome to the SGLI_L2_SCENE wiki!

GCOM-C（しきさい）SGLIのL2 hdf5のファイルをgeotiffに変換し、ESPG4326に地図投影するプログラムです。  
python3系とgdalがインストールされている環境であれば動くと思います。  
# 使い方  
必要なモジュールはL1Bと同じです。  
`python L2_scene.py input.h5 Image_data output.tif`  
Image_dataにはHDF5ファイル内のImage_data内のデータラベルを指定します。

# 関連リンク
[JAXA G-Poral](https://gportal.jaxa.jp/gpr/?lang=ja)  
[気候変動観測衛星「しきさい」(GCOM-C) データ利用ハンドブック](https://gportal.jaxa.jp/gpr/assets/mng_upload/GCOM-C/GCOM-C_SHIKISAI_Data_Users_Handbook_jp.pdf)  
[SGLI レベル1 プロダクト フォーマットガイド](https://gportal.jaxa.jp/gpr/assets/mng_upload/GCOM-C/SGLI_Level1_Product_Format_Description_jp.pdf)  
[GLI高次プロダクト フォーマット説明書](https://gportal.jaxa.jp/gpr/assets/mng_upload/GCOM-C/SGLI_Higher_Level_Product_Format_Description_jp.pdf)  
L1プロダクトの処理は[こちら](https://github.com/TTY6335/SGLI_L1)