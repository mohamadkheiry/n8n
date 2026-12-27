![n8n のバナー画像](https://raw.githubusercontent.com/n8n-io/n8n/master/assets/readme-banner.jpg)

<div align="center" dir="ltr">

[English](../../README.md) · [فارسی](fa.md) · [Deutsch](de.md) · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · **日本語** · [Português (Brasil)](pt-BR.md) · [Русский](ru.md) · [Türkçe](tr.md) · [简体中文](zh-CN.md)

</div>

# n8n – AI エージェントの構築とワークフローの自動化を支えるプラットフォーム

n8n は、AI エージェントやワークフローを構築してデプロイできる fair-code プラットフォームです。キャンバス上での視覚的な操作と独自のコードを組み合わせ、1,500 種類以上の連携機能を利用できます。自社環境でも[クラウド](https://app.n8n.cloud/login)でも実行でき、試作から本番運用まで、実務の自動化を安心して AI に任せられます。

![n8n.io のスクリーンショット](https://raw.githubusercontent.com/n8n-io/n8n/master/assets/n8n-screenshot-readme.png)

## 主な機能

- **AI を前提に設計した自動化プラットフォーム** — 手持ちのデータ、モデル、ツールを使って、AI ワークフローや複数のステップを実行するエージェントを構築し、運用できます
- **提供元に縛られない柔軟なモデル選択** — OpenAI、Anthropic、Google のモデルやオープンソースモデルに接続でき、アーキテクチャを変えずに提供元を切り替えられます
- **試作から本番運用まで** — 条件分岐やツールの呼び出し、人による承認を組み込んだ複数ステップの AI ワークフローを設計し、実行状況を細かく把握できます
- **必要なときはコードも活用** — 画面上の操作と JavaScript、Python、npm パッケージを組み合わせて、高度な AI ワークフローを構築できます
- **企業での利用に対応した AI** — セルフホスティングに対応し、ロールベースのアクセス制御、監査証跡、機密データの取り扱いをサポートして、安全なデプロイを可能にします
- **既存の仕組みを活用** — 1,500 種類以上の連携機能と 9,000 点以上のワークフロー[テンプレート](https://n8n.io/workflows)を使って、既存のシステムに AI を組み込めます

## クイックスタート

インストールスクリプトを使うと、すぐに n8n を試せます（[Docker](https://www.docker.com/) が必要です）。

```sh
curl -fsSL https://get.n8n.io | sh
```

[Docker](https://docs.n8n.io/hosting/installation/docker/) を使って手動でデプロイすることもできます。

```
docker volume create n8n_data
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

ブラウザーで http://localhost:5678 にアクセスすると、エディターが開きます。

## 関連資料

- 📚 [ドキュメント](https://docs.n8n.io)
- 🔧 [1,500 種類以上の連携機能](https://n8n.io/integrations)
- 💡 [ワークフローの例](https://n8n.io/workflows)
- 🤖 [AI と LangChain のガイド](https://docs.n8n.io/advanced-ai/)
- 👥 [コミュニティフォーラム](https://community.n8n.io)
- 📖 [コミュニティによるチュートリアル](https://community.n8n.io/c/tutorials/28)

## サポート

お困りですか？コミュニティフォーラムで質問したり、ほかのユーザーと交流したりできます。
[community.n8n.io](https://community.n8n.io)

## ライセンス

n8n は [fair-code](https://faircode.io) モデルを採用し、[Sustainable Use License](https://github.com/n8n-io/n8n/blob/master/LICENSE.md) と [n8n Enterprise License](https://github.com/n8n-io/n8n/blob/master/LICENSE_EE.md) のもとで配布されています。

- **ソースコードを公開** — いつでもソースコードを確認できます
- **セルフホスティングに対応** — 好きな環境にデプロイできます
- **拡張可能** — 独自のノードや機能を追加できます

追加の機能やサポートをご希望の場合は、[エンタープライズライセンスについてお問い合わせください](mailto:license@n8n.io)。

ライセンスモデルの詳細は、[ドキュメント](https://docs.n8n.io/n8n-community-license/)をご覧ください。

## 開発に参加する

バグを見つけた方 🐛 や新機能のアイデアをお持ちの方 ✨ は、[コントリビューションガイド](https://github.com/n8n-io/n8n/blob/master/CONTRIBUTING.md)をご覧ください。開発環境のセットアップ手順やベストプラクティスをまとめています。

### このリポジトリにプルリクエストを送る

1. [このリポジトリをフォークする](https://github.com/mohamadkheiry/n8n/fork)か、既存のフォークを使います。
2. `mohamadkheiry/n8n` の `master` からブランチを作成します。変更を加えてテストしたら、そのブランチを自分のフォークにプッシュします。
3. [比較ページを開き](https://github.com/mohamadkheiry/n8n/compare/master...master?expand=1)、必要に応じて **compare across forks** を選択します。**base repository** に `mohamadkheiry/n8n`、**base** に `master`、**head repository** に自分のフォーク、**compare** に作成したブランチを指定します。
4. **Create pull request** をクリックし、変更内容とテスト方法を記入してから送信します。

[このリポジトリのプルリクエストを見る](https://github.com/mohamadkheiry/n8n/pulls)

## チームに加わる

自動化の未来を一緒につくりませんか？ぜひ[募集中の職種](https://n8n.io/careers)をご覧ください。皆さんのご応募をお待ちしています！

## n8n とはどういう意味ですか？

**短く答えると**　「nodemation」の略で、「エヌ・エイト・エヌ（n-eight-n）」と読みます。

**詳しく答えると**　「この質問はよく聞かれます（思っていたよりもずっとよく聞かれるんです）。それで、ここに答えを書いておくのが一番かなと思いました。プロジェクトにふさわしく、しかもドメインがまだ空いている名前を探していたのですが、いいなと思いつく名前はどれもすでに取られていることに、すぐに気づきました。それで最終的に選んだのが nodemation です。最初の『node-』には、ノードを使った画面（Node-View）を採用していることと、Node.js を使っていることの二つの意味があります。後ろの『-mation』は、このプロジェクトでお手伝いしたいこと、つまり『automation（自動化）』から取りました。ただ、名前が長いのが気に入らなくて、コマンドラインで毎回こんなに長い名前を打ち込むなんて想像もできませんでした。そこでたどり着いたのが『n8n』です。」 — **Jan Oberhauser、n8n.io 創業者兼 CEO（英語の原文から翻訳）**
