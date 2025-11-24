# JEPX 自動ダウンロードツール (Python + Selenium)

JEPX（日本卸電力取引所）のスポット市場データを  
Selenium を使って自動で CSV ダウンロードし、  
任意のフォルダへ移動する Python スクリプトです。

---

## 💻 主な機能

- JEPX スポット市場ページに自動アクセス
- ボタン操作による CSV 自動ダウンロード
- ダウンロード完了を自動検知（Before/After 比較）
- 1つの CSV ファイルを指定フォルダへ自動移動
- webdriver_manager による ChromeDriver 自動インストール

---

## 🧰 使用技術

| 技術             | 内容                         |
|------------------|------------------------------|
| Python           | 3.x                          |
| Selenium         | 4.x                          |
| webdriver-manager| ChromeDriver 自動管理        |
| ブラウザ         | Google Chrome                |

---

## 🛠 セットアップ手順

### 1. 必要ライブラリをインストール

```bash
pip install selenium
pip install webdriver-manager
```

### 2. リポジトリをクローン

```bash
git clone https://github.com/xxxxx/jepx_auto_download.git
```

### 3. ダウンロード先フォルダの設定

`main.py` 内の以下を自分の環境に合わせて書き換えてください。

```python
destination_folder = r"C:\Users\xxx\OneDrive\デスクトップ\ダウンロードデータ"
```

---

## ▶ 実行方法

```bash
python main.py
```

実行すると、

1. JEPX へアクセス  
2. 「スポット市場 CSV」ボタンを自動クリック  
3. ダウンロードフォルダを監視  
4. 1つだけ落ちた CSV ファイルを指定フォルダへ移動  

まで自動で行います。

---

## 📁 プロジェクト構成

```
jepx_auto_download/
├── main.py
├── README.md
└── requirements.txt
```

---

## 👤 開発者

- 渡辺 浩一（Koichi Watanabe）  
  Python / Selenium / エネルギーデータ自動化

---

## 📄 ライセンス

MIT License

---

## 📝 補足

- 本ツールは公開情報（JEPX 公開データ）の自動取得を目的としています  
- ログインや企業内部データには一切アクセスしません  
- 学習用・個人利用向けのサンプルコードです（商用利用は自己責任でご判断ください）
