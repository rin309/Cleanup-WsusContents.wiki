- これらのファイルはJSON形式で定義されおります。
- 編集にはVisual Studio Codeなどのエディターを使用して、JSONとしてエラーが無いように記述してください。
- https://azure.microsoft.com/ja-jp/products/visual-studio-code/
- Settings.Current.json に定義されていない設定は Settings.Default.json によって補完されます。
- Settings.Default.json は既定値が定義されていますので、編集する必要がある場合は Settings.Current.json を編集・追加してください。Upgrade.batでは確認なしに上書きされます。

# 既定値は以下のファイルを参照してください
- https://github.com/morokoshi/Cleanup-WsusContents/blob/master/Cleanup-WsusContents/Cleanup-WsusContents/Assets/Settings.Current.json
- https://github.com/morokoshi/Cleanup-WsusContents/blob/master/Cleanup-WsusContents/Cleanup-WsusContents/Assets/Settings.Default.json

# Wsus
- WSUSが構成されているサーバー上で実施されることを想定していますので、変更する必要はありません。
## Server
## Port
# DeclineRule
## FeatureUpdatesFilter [配列・複数可]
- 拒否する機能更新プログラムのファイル名に含まれるビルド番号をもとに、拒否する機能更新プログラムを指定
- Filters\FeatureUpdates にあるファイルを指定します
## FeatureUpdatesOutcludeFilter
- 正規表現で指定します
- 64ビット版を除く: ^.*(x64).*$
- 32ビット版・64ビット版を除く: ^.*(x86|x64).*$
## IsDeclineFeatureUpdatesClientBusiness
- ビジネスエディションの機能更新プログラムを拒否対象にします
## IsDeclineFeatureUpdatesClientConsumer
- コンシューマーエディションの機能更新プログラムを拒否対象にします
## QualityUpdatesFilter [配列・複数可]
- 拒否する品質更新プログラムのLegacyNameに含まれるコードネームや分類をもとに、拒否する機能更新プログラムを指定
- Filters\QualityUpdates にあるファイルを指定します
## IsDeclineMsOfficeUpdates
- Officeの分類に含まれる更新プログラムに対して、"TargetMsOfficeArchitecture"に定義された文字列を含む更新プログラムを拒否します
## TargetMsOfficeArchitecture
- 定義された文字列を含む更新プログラムを検索対象とします
# ApproveNeededUpdatesRule [配列・複数可]
- クライアントから必要とされた更新プログラムを、指定されたルールに従って承認します
## QualityUpdates
- 機能更新プログラム以外を対象にします
## FeatureUpdates
- 機能更新プログラムを対象にします
## MinimumWaitDays
- スクリプトが実行されたときに、更新プログラムのリリースから指定された日程を経過したときに承認します
## TargetGroupName
- ターゲットにするコンピューターグループを指定します
- 指定されたグループが存在しない場合は作成されます
# ReservedFile
- 空き領域が少なくなりがちな環境で、スクリプトが正常に動作するためのダミーファイルを作成
## Name
- ファイル名
## Size
- ファイルサイズ
# MaintenanceSql
- Scripts-WsusDBMaintenance.sql を実行する
## SqlCmdPath
- HKLM\SOFTWARE\Microsoft\Microsoft SQL Server\150\Tools\ClientSetup\ODBCToolsPath にパスの記述がない場合、SQLCMD.exeがインストールされているディレクトリを指定します
## ServerPath
- Scripts-WsusDBMaintenance.sql を実行する対象のデータベースを指定します
- Windows Internal Databaseを使用する場合はこのままにします
## ScriptPath
- Scripts-WsusDBMaintenance.sql のパスを指定します
# Log
- ログの保存上限
## IsLogging
- ログの保存を有効にします
## MaximumCount
- 保存されるログの最大数
# RequiresVersion
- 設定ファイルが有効なバージョンの指定
- バージョンのチェックはしていません