# さくら日和ねこ会

さくら色を中心にした、架空の保護猫団体のホームページです。Sveltia CMSとGitHubでページの内容を編集するデモとして作っています。

法人概要には架空の法人名、役員名、事業内容を載せています。支援欄の一回支援と毎月の継続サポートも表示のみで、申込みや決済は行いません。

## 編集の流れ

1. Pine64のローカルネットワークから `/demo-home-page/admin/` を開きます。
2. GitHubのfine-grained personal access tokenでサインインします。対象はこのrepositoryに絞り、ContentsのRead and writeを許可します。
3. 「ホームページ」を編集して保存します。Sveltia CMSが `content/home.json` を `main` にcommitします。
4. `/demo-home-page/` を再読み込みすると、GitHubから最新の公開内容を読み込みます。

ホームページにはAdminへのリンクを表示していません。公開repositoryのため、内容とアップロード画像は誰でも閲覧できます。tokenはブラウザーで入力し、このrepositoryには保存しません。

## ファイル

- `index.html` は日本語のホームページです。
- `admin/index.html` と `admin/config.yml` はSveltia CMSの画面と設定です。
- `content/home.json` はCMSから編集するページ内容です。
- `media/` は公開する画像の保存先です。
