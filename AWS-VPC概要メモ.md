## はじめに
この記事では AWS の VPC の勉強メモを書きます。

## VPC 基本的な機能

論理的な仮想ネットワークでAWSリソースを起動できるようにする。
(AWSアカウントを作るとデフォルトで１つ設定される。)

## VPC の使い方

VPCを設定し、その中でIPアドレスとサブネットを設定することで
仮想的な分離されたネットワークを作成・管理することができる。

サブネット等の使い方はAWS以外で出てくるサブネットとほとんど同じ。
もちろん、他のネットワークとの接続等も柔軟に対応することができる。

## VPC の設定範囲

同一リージョン内であれば複数のAZをまたがって設定できる。
サブネットはAZ内に設定できる。

## VPC の外側との通信

パブリックサブネットを使用してパブリックのAWSネットワークを通して接続
または VPCエンドポイントを使用したプライベートアクセス

## VPC とオンプレミスの組み合わせ

VPCとオンプレミスをVPNや専用線で接続することで全体をプライベートなネットワークに止めることもできる。

## 参考サイト
https://aws.amazon.com/jp/vpc/?vpc-blogs.sort-by=item.additionalFields.createdDate&vpc-blogs.sort-order=desc
https://business.ntt-east.co.jp/content/cloudsolution/column-112.html
