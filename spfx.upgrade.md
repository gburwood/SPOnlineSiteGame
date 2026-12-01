# Upgrade project SPOnlineSiteGame-client-side-solution to v1.24.1

Date: 12/1/2026

## Findings

Following is the list of steps required to upgrade your project to SharePoint Framework version 1.24.1. [Summary](#Summary) of the modifications is included at the end of the report.

### FN001001 @microsoft/sp-core-library | Required

Upgrade SharePoint Framework dependency package @microsoft/sp-core-library

Execute the following command:

```sh
npm i -SE @microsoft/sp-core-library@1.24.1
```

File: [./package.json:19:5](./package.json)

### FN001002 @microsoft/sp-lodash-subset | Required

Upgrade SharePoint Framework dependency package @microsoft/sp-lodash-subset

Execute the following command:

```sh
npm i -SE @microsoft/sp-lodash-subset@1.24.1
```

File: [./package.json:23:5](./package.json)

### FN001003 @microsoft/sp-office-ui-fabric-core | Required

Upgrade SharePoint Framework dependency package @microsoft/sp-office-ui-fabric-core

Execute the following command:

```sh
npm i -SE @microsoft/sp-office-ui-fabric-core@1.24.1
```

File: [./package.json:24:5](./package.json)

### FN001004 @microsoft/sp-webpart-base | Required

Upgrade SharePoint Framework dependency package @microsoft/sp-webpart-base

Execute the following command:

```sh
npm i -SE @microsoft/sp-webpart-base@1.24.1
```

File: [./package.json:22:5](./package.json)

### FN001021 @microsoft/sp-property-pane | Required

Upgrade SharePoint Framework dependency package @microsoft/sp-property-pane

Execute the following command:

```sh
npm i -SE @microsoft/sp-property-pane@1.24.1
```

File: [./package.json:21:5](./package.json)

### FN001023 @microsoft/sp-component-base | Required

Upgrade SharePoint Framework dependency package @microsoft/sp-component-base

Execute the following command:

```sh
npm i -SE @microsoft/sp-component-base@1.24.1
```

File: [./package.json:20:5](./package.json)

### FN001034 @microsoft/sp-adaptive-card-extension-base | Optional

Install SharePoint Framework dependency package @microsoft/sp-adaptive-card-extension-base

Execute the following command:

```sh
npm i -SE @microsoft/sp-adaptive-card-extension-base@1.24.1
```

File: [./package.json:14:3](./package.json)

### FN002002 @microsoft/sp-module-interfaces | Required

Upgrade SharePoint Framework dev dependency package @microsoft/sp-module-interfaces

Execute the following command:

```sh
npm i -DE @microsoft/sp-module-interfaces@1.24.1
```

File: [./package.json:42:5](./package.json)

### FN002022 @microsoft/eslint-plugin-spfx | Required

Upgrade SharePoint Framework dev dependency package @microsoft/eslint-plugin-spfx

Execute the following command:

```sh
npm i -DE @microsoft/eslint-plugin-spfx@1.24.1
```

File: [./package.json:28:5](./package.json)

### FN002023 @microsoft/eslint-config-spfx | Required

Upgrade SharePoint Framework dev dependency package @microsoft/eslint-config-spfx

Execute the following command:

```sh
npm i -DE @microsoft/eslint-config-spfx@1.24.1
```

File: [./package.json:29:5](./package.json)

### FN002030 @microsoft/spfx-web-build-rig | Required

Upgrade SharePoint Framework dev dependency package @microsoft/spfx-web-build-rig

Execute the following command:

```sh
npm i -DE @microsoft/spfx-web-build-rig@1.24.1
```

File: [./package.json:30:5](./package.json)

### FN002034 @microsoft/spfx-heft-plugins | Required

Upgrade SharePoint Framework dev dependency package @microsoft/spfx-heft-plugins

Execute the following command:

```sh
npm i -DE @microsoft/spfx-heft-plugins@1.24.1
```

File: [./package.json:31:5](./package.json)

### FN010001 .yo-rc.json version | Recommended

Update version in .yo-rc.json

```json
{
  "@microsoft/generator-sharepoint": {
    "version": "1.24.1"
  }
}
```

File: [./.yo-rc.json:8:5](./.yo-rc.json)

### FN027004 serialize-javascript | Required

Install SharePoint Framework dev dependency package serialize-javascript

Execute the following command:

```sh
npm i -DE serialize-javascript@^7.1.3
```

File: [./package.json:26:3](./package.json)

### FN001008 react | Required

Upgrade SharePoint Framework dependency package react

Execute the following command:

```sh
npm i -SE react@18.3.1
```

File: [./package.json:16:5](./package.json)

### FN001009 react-dom | Required

Upgrade SharePoint Framework dependency package react-dom

Execute the following command:

```sh
npm i -SE react-dom@18.3.1
```

File: [./package.json:17:5](./package.json)

### FN002015 @types/react | Required

Upgrade SharePoint Framework dev dependency package @types/react

Execute the following command:

```sh
npm i -DE @types/react@18.2.79
```

File: [./package.json:39:5](./package.json)

### FN002016 @types/react-dom | Required

Upgrade SharePoint Framework dev dependency package @types/react-dom

Execute the following command:

```sh
npm i -DE @types/react-dom@18.2.25
```

File: [./package.json:40:5](./package.json)

### FN002031 @rushstack/heft | Required

Upgrade SharePoint Framework dev dependency package @rushstack/heft

Execute the following command:

```sh
npm i -DE @rushstack/heft@1.3.2
```

File: [./package.json:32:5](./package.json)

### FN012021 tsconfig.json watchOptions.excludeDirectories property | Required

Update tsconfig.json watchOptions.excludeDirectories property

```json
{
  "watchOptions": {
    "excludeDirectories": ["**/teams","**/temp/copilot"]
  }
}
```

File: [./tsconfig.json:1:1](./tsconfig.json)

### FN020001 @types/react | Required

Add resolution for package @types/react

```json
{
  "resolutions": {
    "@types/react": "18.2.79"
  }
}
```

File: [./package.json:48:5](./package.json)

### FN021003 package.json engines.node | Required

Update package.json engines.node property

```json
{
  "engines": {
    "node": ">=22.14.0 <23.0.0 || >=24.0.0 <25.0.0 || >=26.0.0 <27.0.0"
  }
}
```

File: [./package.json:6:5](./package.json)

### FN027001_REMOVE @rushstack/heft | Required

Remove existing SharePoint Framework override dependency package @rushstack/heft

Execute the following command:

```sh
npm pkg delete overrides.@rushstack/heft
```

File: [./package.json:45:5](./package.json)

### FN027001 @rushstack/heft | Required

Upgrade SharePoint Framework override dependency package @rushstack/heft

Execute the following command:

```sh
npm pkg set overrides.@rushstack/heft=1.3.2
```

File: [./package.json:45:5](./package.json)

### FN027002 qs | Required

Install SharePoint Framework dev dependency package qs

Execute the following command:

```sh
npm i -DE qs@>=6.15.2
```

File: [./package.json:26:3](./package.json)

### FN027003 uuid | Required

Install SharePoint Framework dev dependency package uuid

Execute the following command:

```sh
npm i -DE uuid@>=11.1.1
```

File: [./package.json:26:3](./package.json)

### FN002025 eslint-plugin-react-hooks | Required

Upgrade SharePoint Framework dev dependency package eslint-plugin-react-hooks

Execute the following command:

```sh
npm i -DE eslint-plugin-react-hooks@5.2.0
```

File: [./package.json:41:5](./package.json)

### FN002024 eslint | Required

Upgrade SharePoint Framework dev dependency package eslint

Execute the following command:

```sh
npm i -DE eslint@9.37.0
```

File: [./package.json:37:5](./package.json)

### FN015016 eslint.config.js | Required

Add file eslint.config.js

Execute the following command:

```sh
@'
const spfxProfile = require('@microsoft/eslint-config-spfx/lib/flat-profiles/react');

module.exports = [
  ...spfxProfile,
  {
    files: ['**/*.ts', '**/*.tsx'],
    languageOptions: {
      parserOptions: {
        tsconfigRootDir: __dirname,
        project: './tsconfig.json'
      }
    }
  }
];
'@ | Out-File -FilePath "eslint.config.js"
```

File: [eslint.config.js](eslint.config.js)

### FN015008 .eslintrc.js | Required

Remove file .eslintrc.js

Execute the following command:

```sh
Remove-Item ".eslintrc.js"
```

File: [.eslintrc.js](.eslintrc.js)

### FN002021 @rushstack/eslint-config | Required

Remove SharePoint Framework dev dependency package @rushstack/eslint-config

Execute the following command:

```sh
npm un -D @rushstack/eslint-config
```

File: [./package.json:27:5](./package.json)

### FN002032 @typescript-eslint/parser | Required

Remove SharePoint Framework dev dependency package @typescript-eslint/parser

Execute the following command:

```sh
npm un -D @typescript-eslint/parser
```

File: [./package.json:35:5](./package.json)

### FN002035 @types/heft-jest | Required

Remove SharePoint Framework dev dependency package @types/heft-jest

Execute the following command:

```sh
npm un -D @types/heft-jest
```

File: [./package.json:33:5](./package.json)

### FN002036 @types/jest | Required

Install SharePoint Framework dev dependency package @types/jest

Execute the following command:

```sh
npm i -DE @types/jest@30.0.0
```

File: [./package.json:26:3](./package.json)

### FN022001 Scss file import | Required

Remove scss file import

```scss
@import '~@fluentui/react/dist/sass/References.scss'
```

File: [src\webparts\siteGame\components\SiteGame.module.scss](src\webparts\siteGame\components\SiteGame.module.scss)

### FN022002 Scss file import | Optional

Add scss file import

```scss
@import 'pkg:@fluentui/react/dist/sass/References.scss'
```

File: [src\webparts\siteGame\components\GameCharacterSelector\GameCharacterSelector.module.scss](src\webparts\siteGame\components\GameCharacterSelector\GameCharacterSelector.module.scss)

### FN022002 Scss file import | Optional

Add scss file import

```scss
@import 'pkg:@fluentui/react/dist/sass/References.scss'
```

File: [src\webparts\siteGame\components\PlayerSelectionModal\PlayerSelectionModal.module.scss](src\webparts\siteGame\components\PlayerSelectionModal\PlayerSelectionModal.module.scss)

### FN022002 Scss file import | Optional

Add scss file import

```scss
@import 'pkg:@fluentui/react/dist/sass/References.scss'
```

File: [src\webparts\siteGame\components\SiteGame.module.scss](src\webparts\siteGame\components\SiteGame.module.scss)

### FN017001 Run npm dedupe | Optional

If, after upgrading npm packages, when building the project you have errors similar to: "error TS2345: Argument of type 'SPHttpClientConfiguration' is not assignable to parameter of type 'SPHttpClientConfiguration'", try running 'npm dedupe' to cleanup npm packages.

Execute the following command:

```sh
npm dedupe
```

File: [./package.json](./package.json)

## Summary

### Execute script

```sh
npm pkg delete overrides.@rushstack/heft
npm un -D @rushstack/eslint-config @typescript-eslint/parser @types/heft-jest
npm i -SE @microsoft/sp-core-library@1.24.1 @microsoft/sp-lodash-subset@1.24.1 @microsoft/sp-office-ui-fabric-core@1.24.1 @microsoft/sp-webpart-base@1.24.1 @microsoft/sp-property-pane@1.24.1 @microsoft/sp-component-base@1.24.1 @microsoft/sp-adaptive-card-extension-base@1.24.1 react@18.3.1 react-dom@18.3.1
npm i -DE @microsoft/sp-module-interfaces@1.24.1 @microsoft/eslint-plugin-spfx@1.24.1 @microsoft/eslint-config-spfx@1.24.1 @microsoft/spfx-web-build-rig@1.24.1 @microsoft/spfx-heft-plugins@1.24.1 serialize-javascript@^7.1.3 @types/react@18.2.79 @types/react-dom@18.2.25 @rushstack/heft@1.3.2 qs@>=6.15.2 uuid@>=11.1.1 eslint-plugin-react-hooks@5.2.0 eslint@9.37.0 @types/jest@30.0.0
npm pkg set overrides.@rushstack/heft=1.3.2
npm i
npm dedupe
@'
const spfxProfile = require('@microsoft/eslint-config-spfx/lib/flat-profiles/react');

module.exports = [
  ...spfxProfile,
  {
    files: ['**/*.ts', '**/*.tsx'],
    languageOptions: {
      parserOptions: {
        tsconfigRootDir: __dirname,
        project: './tsconfig.json'
      }
    }
  }
];
'@ | Out-File -FilePath "eslint.config.js"
Remove-Item ".eslintrc.js"
```

### Modify files

#### [./.yo-rc.json](./.yo-rc.json)

Update version in .yo-rc.json:

```json
{
  "@microsoft/generator-sharepoint": {
    "version": "1.24.1"
  }
}
```

#### [./tsconfig.json](./tsconfig.json)

Update tsconfig.json watchOptions.excludeDirectories property:

```json
{
  "watchOptions": {
    "excludeDirectories": ["**/teams","**/temp/copilot"]
  }
}
```

#### [./package.json](./package.json)

Add resolution for package @types/react:

```json
{
  "resolutions": {
    "@types/react": "18.2.79"
  }
}
```

Update package.json engines.node property:

```json
{
  "engines": {
    "node": ">=22.14.0 <23.0.0 || >=24.0.0 <25.0.0 || >=26.0.0 <27.0.0"
  }
}
```

#### [src\webparts\siteGame\components\SiteGame.module.scss](src\webparts\siteGame\components\SiteGame.module.scss)

Remove scss file import:

```scss
@import '~@fluentui/react/dist/sass/References.scss'
```

Add scss file import:

```scss
@import 'pkg:@fluentui/react/dist/sass/References.scss'
```

#### [src\webparts\siteGame\components\GameCharacterSelector\GameCharacterSelector.module.scss](src\webparts\siteGame\components\GameCharacterSelector\GameCharacterSelector.module.scss)

Add scss file import:

```scss
@import 'pkg:@fluentui/react/dist/sass/References.scss'
```

#### [src\webparts\siteGame\components\PlayerSelectionModal\PlayerSelectionModal.module.scss](src\webparts\siteGame\components\PlayerSelectionModal\PlayerSelectionModal.module.scss)

Add scss file import:

```scss
@import 'pkg:@fluentui/react/dist/sass/References.scss'
```