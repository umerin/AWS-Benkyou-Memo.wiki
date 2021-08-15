## はじめに
この記事では AWS の IAM の勉強メモを書きます。

## IAM 基本的な機能

1. ユーザー認証の提供
1. アクセス権限の付与

## ルートユーザーと IAMユーザー
IAMユーザーというユーザーを作成することができる。

強すぎる権限を持つルートユーザーは基本的に使用せず、
権限が制限されているIAMユーザーを使用する。

ルートユーザーでは IAMユーザーには許可されていない一部の操作も行うことができる。

IAMユーザーはIAMグループ単位で管理することができる。

## IAMポリシー
AWS での操作の許可・拒否を設定できる。
IAMユーザー、IAMユーザーグループ、IAMロール、リソースにアタッチすることで操作権限を設定できる。
※アタッチ可能なリソースは限られる

IAMポリシーは json形式で記述される。

## IAMロール
AWSアカウントやその他のユーザー、アプリケーションやサービスにアクセス権を付与する仕組み。

## 参考サイト
https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/access_policies.html
https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/id_roles.html
https://www.wafcharm.com/blog/aws-iam-for-beginners/
