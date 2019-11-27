# Serverless Security Nuwebaのホワイトペーパー

## Don’t think serverless security, think application security.
* サーバーレスが新しいリスクをもたらすという考えは間違っている。
* だからといって、アプリケーションのセキュリティレベルが変わるわけではない。
* DevSecOpsチームはアプリケーションレイヤーのセキュリティに注力すればいいので、管理は容易になる。

## By directly managing all but the application layer, providers can apply security practices that better secure them and their customers.
* 例えば、FargateやLambdaはCPUの脆弱性SpectreとMeltdownに対して、即パッチが当てられましたが、他のサービスではユーザが自分でパッチを当てる必要がありました。
* サーバレス特有の攻撃としてDenial-of-Wallet(DoW)があり、攻撃者がサーバレスアプリケーションに対して負荷をかけることは事実ですが、例えば、AWS Lambdaは、デフォルトで同時実行を1,000に制限しています。更に、AWSのようなFaaSプロバイダーは、個々のLambda関数に同時実行制限を設定する機能をユーザーに提供しまています。同時実行制限に達すると、アプリケーションはサービス拒否(DoS)攻撃と検知します。これは厄介な問題ですが、サーバーレスアプリケーション固有のものではありません。
### サーバーレスに対する攻撃の特徴
* サーバーレス環境に対して過剰なIAMを与えることは、攻撃者に悪用される危険性を孕んでいますが、functions単一に対しての権限となるため、攻撃の範囲は攻撃の単位は限定的になります。
* サーバーレスが実行される時間は短いため、攻撃者が活動できる時間も制限され、永続的な攻撃も防止できます。
* 異常を見つけやすく、制限を適用しやすいです。サーバレスに持たせる機能は限定的で、コンテナやVM等の大きなユニットと比較しても小さな異常を見つけやすいです。また、別のアーキテクチャ適用な複雑なセキュリティ制限を適用するのも簡単です。

## If an attacker gains access to one function, the　scope of the attack is significantly limited.
### サーバーレスは安全だが、なぜ新しいソリューションが必要になるのか
* サーバーレスは従来のアーキテクチャよりも、優れたセキュリティを提供しますが完全なセキュリティを提供しているわけでは有りません。
* チームはインフラを意識せずアプリケーションの保護に集中することが出来ます。
* 課題は、既存の多くのセキュリティツールとベストプラクティス(WAF等)が、サーバーレスでは効果的ではないことです。

## Serverless architectures abstract the underlying infrastructure, and affects the ability of security teams to control and monitor the application’s environment. 
* AlertMeのCTOであるJeremy Daly氏は「開発者はアプリケーションのセキュリティに責任を負う必要があり、WAFを使用する従来のアプリケーションでは、部分的にしか問題に対処できない」と述べています。
* 開発者とDevSecOpsチームは以下に対処する必要があります。
* * * 限られている可視性




