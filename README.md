# Coincheck AI Analyst

**暗号資産トレード支援ツール - AIファンダメンタルズ分析 & 数理モデルによる市場スキャン**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

## 📋 概要

Coincheck AI Analystは、AIと数理モデルを組み合わせた暗号資産投資支援ツールです。Google Gemini APIを活用したファンダメンタルズ分析と、モンテカルロシミュレーションによる定量的な投資判断を提供します。

### 主な機能

1. **🤖 AI ファンダメンタルズ分析**
   - Google Gemini API + Search Groundingによる最新ニュース分析
   - BTC、ETH、マクロ経済指標の総合評価
   - 市場環境レポートの自動生成

2. **📊 全通貨トレード推奨スキャナー**
   - Coincheck取扱21銘柄の自動分析
   - モンテカルロシミュレーション（1000回 × 7日間）
   - リスク・リターン・コストを考慮した総合スコアリング

3. **📈 可視化機能**
   - 価格トレンドチャート（過去30日 + 7日予測）
   - 行動シミュレーション比較グラフ
   - 分析結果の画像エクスポート（PNG保存・クリップボードコピー）

## 🚀 使い方

### インストール

このプロジェクトは**単一のHTMLファイル**で動作します。サーバー不要で、ブラウザで直接開くだけで使用できます。

```bash
# リポジトリをクローン
git clone https://github.com/yourusername/coincheck-trend-analysis.git
cd coincheck-trend-analysis

# ブラウザで開く
open index.html  # macOS
# または
start index.html  # Windows
# または
xdg-open index.html  # Linux
```

### 起動方法

1. **ブラウザで `index.html` を開く**
2. **Gemini API Keyを入力**（オプション）
   - [Google AI Studio](https://aistudio.google.com/app/apikey)で無料取得
   - 入力しない場合、ファンダメンタルズ分析機能は使用不可
3. **「分析を開始する」ボタンをクリック**

### 使用手順

#### 1. AI ファンダメンタルズ分析

![Fundamental Analysis](https://via.placeholder.com/800x400?text=AI+Fundamental+Analysis)

- **「最新分析を実行」**ボタンをクリック
- AIが直近1週間のニュースを検索・分析
- 市場環境レポートを生成（買い時/様子見/警戒の判定）
- 結果を画像保存・コピー可能

#### 2. 全通貨トレード推奨スキャナー

![Market Scanner](https://via.placeholder.com/800x400?text=Market+Scanner)

- **「スキャン実行」**ボタンをクリック
- 21銘柄の価格データを自動取得
- 各銘柄のリスク・リターン・コストを計算
- BUY候補があれば推奨を表示、なければWAIT判定

#### 3. 結果の解釈

**推奨カード:**
- **BUY**: 期待リターンがコストを上回り、リスクも許容範囲内
- **WAIT**: 条件を満たす銘柄なし（現金保有推奨）

**Metrics:**
- **μ (Mu)**: 期待リターン（1週間後の予測上昇率）
- **σ (Sigma)**: リスク（ボラティリティ）
- **κ (Kappa)**: 推定コスト（Coincheck販売所スプレッド 4%〜）
- **スコア**: `μ - κ`（コスト控除後の期待リターン）

## 🔧 技術仕様

### アーキテクチャ

```
index.html (Single Page Application)
├── Google Gemini API (ファンダメンタルズ分析)
├── CryptoCompare API (市場データ取得)
└── クライアントサイド計算
    ├── モンテカルロシミュレーション
    ├── ボラティリティ計算
    └── リスク評価
```

### 使用技術

| 技術 | 用途 |
|------|------|
| **HTML5** | マークアップ |
| **JavaScript (ES6+)** | ロジック実装 |
| **Tailwind CSS** | UIスタイリング |
| **Chart.js** | データ可視化 |
| **Gemini API** | AI分析 |
| **CryptoCompare API** | 暗号資産価格データ |
| **html2canvas** | 画像エクスポート |
| **marked.js** | Markdown レンダリング |
| **Lucide Icons** | アイコン |

### 計算ロジック

#### モンテカルロシミュレーション

```javascript
// 幾何ブラウン運動モデル
dS = S * (μ * dt + σ * dW)

// パラメータ
- μ (drift): 過去365日のリターンから計算
- σ (volatility): 日次リターンの標準偏差
- runs: 1000回
- days: 7日間
```

#### スコアリング

```javascript
score = μ - κ

// 判定条件
- BUY候補: score > 0 AND score >= 0.52 * σ AND (下限リスク - κ) > -15%
- 除外: 上記以外
```

#### 動的コスト計算

```javascript
κ = base_spread + (0.5 * σ)
// base_spread: 4% (Coincheck販売所の基本スプレッド)
// ボラティリティが高いほどコストも増加
```

## 📊 対応銘柄

Coincheck取扱21銘柄に対応:

| 銘柄 | シンボル | 銘柄 | シンボル | 銘柄 | シンボル |
|------|----------|------|----------|------|----------|
| Bitcoin | BTC | Ethereum | ETH | Ripple | XRP |
| Ethereum Classic | ETC | Lisk | LSK | NEM | XEM |
| Litecoin | LTC | Bitcoin Cash | BCH | Monacoin | MONA |
| Stellar | XLM | Qtum | QTUM | BAT | BAT |
| IOST | IOST | Enjin | ENJ | Sandbox | SAND |
| Polkadot | DOT | Chainlink | LINK | Polygon | MATIC |
| Avalanche | AVAX | Shiba Inu | SHIB | Solana | SOL |

## ⚠️ 免責事項

**このツールは教育・研究目的のみで提供されています。**

- 投資判断は自己責任で行ってください
- 過去のデータは将来の成果を保証しません
- 実際の取引コストは変動します
- 暗号資産投資には高リスクが伴います

## 🔐 プライバシー & セキュリティ

- **完全クライアントサイド**: データはブラウザ内でのみ処理
- **API Keyはローカル保存されません**: ページリロードでクリア
- **外部送信なし**: Gemini API, CryptoCompare API以外への通信なし

## 📝 ライセンス

MIT License - 詳細は [LICENSE](LICENSE) ファイルを参照

## 🤝 コントリビューション

プルリクエスト・イシュー歓迎！

1. このリポジトリをフォーク
2. フィーチャーブランチを作成 (`git checkout -b feature/amazing-feature`)
3. 変更をコミット (`git commit -m 'Add amazing feature'`)
4. ブランチにプッシュ (`git push origin feature/amazing-feature`)
5. プルリクエストを作成

## 📧 お問い合わせ

質問・バグ報告は [Issues](https://github.com/yourusername/coincheck-trend-analysis/issues) まで

## 🙏 謝辞

- [Google Gemini API](https://ai.google.dev/)
- [CryptoCompare API](https://www.cryptocompare.com/)
- [Chart.js](https://www.chartjs.org/)
- [Tailwind CSS](https://tailwindcss.com/)

---

**Made with ❤️ for Crypto Traders**
