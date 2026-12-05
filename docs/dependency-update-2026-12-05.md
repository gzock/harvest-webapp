# 2026-12-05 依存更新

npm公式レジストリとGitHub Actionsの公式リリースを確認し、最新の互換バージョンでlockを再生成しました。AWSへの配布は行っていません。

## 主な変更

| 対象 | 更新前 | 更新後 |
|---|---|---|
| Node.js | 24.19.0 | 26.14.0 LTS |
| npm | 11.9.0 | 12.2.3 |
| Angular本体 | 22.2.3 | 22.3.2 |
| Angular CLI / build | 22.2.4 | 22.3.0 |
| Material / CDK | 22.2.4 | 22.3.2 |
| Bootstrap / tslib | 5.3.8 / 2.8.1 | 5.3.9 / 2.9.1 |
| Playwright | 1.64.1 | 1.65.2 |
| Vitest / coverage-v8 | 5.0.5 | 5.1.2 |
| jsdom | 30.1.3 | 31.0.1 |
| ESLint / angular-eslint | 10.13.0 / 22.6.0 | 10.16.0 / 22.8.0 |
| typescript-eslint / @types/node | 8.72.0 / 24.19.2 | 8.74.0 / 26.6.11 |

CIのcheckout、setup-node、upload-artifactも最新の安定リリースへ更新しました。Node、npm、型定義の系列を揃え、CIではnpm 12.2.3を明示的にインストールします。

## 互換性の扱い

- Angular 22.3が要求するTypeScriptは`>=6.0 <6.1`です。最新版の7へは上げず、対応系列の最新6.0.3を維持しています。
- openapi-typescript 7.13.0のpeerはTypeScript 5系なので、`tools/api-codegen`の5.9.3を維持しています。API snapshotと生成物の変更はありません。
- Angular本体・CLI・Materialの公式migrationを確認しました。このminor更新で必要な追加ソース変更はありません。CLIの任意のライブラリビルダー移行は、このアプリには適用していません。
- 上流依存の更新で不要になったViteとminimatchのoverrideを削除しました。majorを強制置換する設定は残していません。
- npm 12のinstall script制御に合わせ、ビルドに使うネイティブ依存5件だけをバージョン付きの`allowScripts`に登録しています。更新後の`npm ci`で再現性を確認しました。
- Angularのanimationsとplatform-browser-dynamicは非推奨ですが、今回の互換性を保つ依存更新では利用方式を変更していません。

## 検証

- npm 12.2.3でクリーンインストール成功。`npm ls --depth=0`にpeer依存エラーはありません。
- ESLint、TypeScript、API契約・生成型の整合性検査が成功しました。
- unit/componentテスト75件、配布スクリプトテスト6件が成功しました。
- 本番ビルドが成功しました。
- PlaywrightのChromiumでE2E 10件が成功しました。認証、プロジェクト操作、実JPEGのリサイズとアップロード、帳票ジョブ、権限切替を含みます。
- `npm audit`は本番・開発依存とも既知の脆弱性0件でした。前回残っていたAPI型生成経路のmoderateも解消しています。

E2EはAPIとCognitoをモックしています。実AWS認証や本番データとの結合試験、再デプロイは行っていません。

## 参照

- [Angularのバージョン互換表](https://angular.dev/reference/versions)
- [Angular compiler-cli 22.3.2のpeer条件](https://registry.npmjs.org/@angular/compiler-cli/22.3.2)
- [openapi-typescript 7.13.0のpeer条件](https://registry.npmjs.org/openapi-typescript/7.13.0)
- [npm install scriptの許可設定](https://docs.npmjs.com/cli/v12/commands/npm-install-scripts)
