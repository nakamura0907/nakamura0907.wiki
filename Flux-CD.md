# Flux CD

## Flux CLIのインストール

ドキュメントの[Flux CLI](https://fluxcd.io/flux/cmd/)に記載のインストール手順を参考にする。

```bash
curl -s https://fluxcd.io/install.sh | sudo FLUX_VERSION=2.0.0 bash
```
## セットアップ手順

### 前提条件

- Flux CLIコマンドがインストールされていること
- Personal access tokenを発行していること
  - 対象リポジトリへの権限があること
    - `Administration`
    - `Contents`

### 初回セットアップ時

監視対象のブランチにコミットすることになるため、保護されている場合はエラーが発生する。

```bash
export GITHUB_TOKEN=<token>
export GITHUB_USER=<ユーザー名>

flux bootstrap github \
  --token-auth \
  --owner=$GITHUB_USER \
  --repository=<repository> \
  --branch=<branch> \
  --path=./<path> \
  --personal

# 例
flux bootstrap github \
  --token-auth \
  --owner=$GITHUB_USER \
  --repository=homelab-infrastructure \
  --branch=develop \
  --path=./kubernetes/clusters/production \
  --personal
```

### すでにマニフェストファイルが存在する場合

上記のコマンドを実行した後や、保護されているブランチを監視対象としたい場合は以下のコマンドを実行する。

```bash
cd <Flux CDのマニフェストファイルがあるディレクトリ>
kubectl apply -k .

kubectl create secret generic flux-system \
  --namespace=flux-system \
  --from-literal=username="$GITHUB_USER" \
  --from-literal=password="$GITHUB_TOKEN"

flux reconcile source git flux-system
flux get kustomizations --watch
```
## トラブルシューティング

### Flux CD トラブルシューティング

[Troubleshooting cheatsheet](https://fluxcd.io/flux/cheatsheets/troubleshooting/)

### Flux CDのインストールでエラーになる

以下のコマンドで状態を確認する。

```bash
flux get kustomizations --watch
flux get sources git
```

### 同じ名前空間内で同じkindがあるとすべて置き換えられてしまう

patches[].path.target.nameを指定する
