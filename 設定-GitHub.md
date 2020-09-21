ここでは、play.jsからGitHubにプロジェクトを新規でプッシュする手順を紹介します。

## GitHubに予め空のリポジトリを作成しておく

リポジトリにはファイル（README.md、.gitignore、LICENSE.mdなど）を置かない方が楽です。

## Termius等でSSHの鍵を生成する

GitHubへの接続は、HTTPSではうまくいきませんでしたので、SSHでの接続を紹介します。

SSHで接続するには鍵を生成する必要があります。iOS上では、例えばTermiusで生成できます。

[Termius - SSH client](https://apps.apple.com/jp/app/termius-ssh-client/id549039908?uo=4)

左のメニューから `Keychain` を選択して、
右上の `+` アイコンをタップし、`Generate Key` を選択します。
以下を入力して `Save` をタップしてください。

* Name: (空欄でOK)
* Type: RSA
* Key Size: 2048
* Cipher: AES-256
* Passphrase: (空欄でOK)

すると、`Keychain` に生成した鍵が表示されますので、長押しして `Edit` を選択してください。
表示された情報の中に `Private` と `Public` というものがありますので、これを控えておきます。

## GitHubに公開鍵を登録する

GitHubの `Personal settings` を開き、`SSH and GPG keys` を選択します。
`New SSH key` をタップし、以下を入力して `Add SSH key` をタップしてください。

* Title: (任意)
* Key: (Termiusで控えたPublicの値)

## play.jsのGit設定を変更する

## commitおよびpushを行う

