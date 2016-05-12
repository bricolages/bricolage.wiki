ジョブクラスごとのオプションは bricolage JOB_CLASS --help で見られます

| カテゴリ  | ジョブクラス    | 説明                    |
|----------|----------------|-------------------------|
| SQL      | create         | テーブル作成 |
| SQL      | insert-delta   | 差分更新 |
| SQL      | insert         | 単純INSERT |
| SQL      | rebuild-drop   | drop-create型の洗い替え |
| SQL      | rebuild-rename | create-swap型の洗い替え |
| SQL      | sql            | 任意SQL |
| Redshift | load           | Redshiftバルクロード（COPY） |
| Redshift | streaming_load | S3キューを使った間欠ロード |
| Redshift | unload         | Redshiftバルクエクスポート（UNLOAD） |
| MySQL    | my-export      | MySQLバルクエクスポート |
| MySQL    | my-import      | MySQLからRedshiftへのバルクインポート |
| TD       | td-delete      | Treasure Dataテーブルのデータ削除 |
| TD       | td-export      | Treasure Dataからのエクスポート |
| S3       | s3-put         | S3へのアップロード |
| Redis    | redis-export   | RedshiftからRedisへのバルクエクスポート |
| misc     | exec           | 任意コマンド実行 |
| misc     | noop           | 何もせず成功または失敗する |
| misc     | wait-file      | ファイルが作成されるか、任意の条件を満たすのを待つ |
