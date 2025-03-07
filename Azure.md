# SAML認証

## 認証認可の流れ

> SP:アプリ、IDP:認証サーバー
1. ブラウザ⇒SP：Webアクセス
2. SP⇒ブラウザ：認証要求のリダイレクト指示
3. ブラウザ⇒IDP：フェデレーション認証
4. IDP⇒認証サービス：認証
5. 認証サービス⇒：アサーションの署名と発行
6. IDP⇒ブラウザ：アサーションの発行
7. ブラウザ⇒SP：アサーションの連携
8. SP⇒ブラウザ：認可後、画面表示

## Azure上での実装

App Service上でのSAML認証実装は、Azureの標準機能ではサポートされていないので
オープンソースで提供されているSAML Toolkit for JavaをWebプロジェクトに組み込んで実装する。

### SAML Toolkit for JAVA のビルド

- Java Cryptography Extension (JCE) のダウンロード

　　JDK8を使用してコンパイルする場合に必要。  
　　「/[JAVA_HOME]/jre/lib/security」上の「local_policy.jar」「US_export_policy.jar」の置き換えが必要

- SAML Toolkit for Java のダウンロード

　　https://github.com/SAML-Toolkits/java-saml?tab=readme-ov-file

- Eclipseなどで、core, toolkitプロジェクトを読み込み

　　[ファイル]-[インポート]メニューより、「Maven：既存のMavenプロジェクト」を選択し上記2つのプロジェクトを開く

- 依存するJARファイルをダウンロード

　　既存のWebプロジェクトで使用しているJARライブラリとバッティングする可能性があるので  
　　作成するJAR内に依存するライブラリをリロケーションしておいた方がいい

　　https://jar-download.com/artifacts/com.onelogin/java-saml など

| JAR | 使用 | 参考 |
| --- | --- | --- |
| java-saml-x.x.x.jar | ✕ | 自前で作成 |
| java-saml-core-x.x.x.jar | ✕ | 自前で作成 |
| commons-codec-x.x.jar | 〇 | org.apache.commons.codec |
| commons-lang3-x.x.jar | 〇 | org.apache.commons.lang3 |
| jakarta.activation-api-x.x.x.jar | 〇 | javax.activation |
| jakarta.xml.bind-api-x.x.x.jar | 〇 | javax.xml.bind |
| joda-time-x.x.x.jar | 〇 | org.joda.time |
| slf4j-api-x.x.x.jar | 〇 | org.slf4j |
| stax2-api-x.x.jar | 〇 | org.codehaus.stax2 |
| woodstox-core-x.x.x.jar | 〇 | com.ctc.wstx |
| xmlsec-x.x.x.jar | 〇 | org.apache.jcp.xml.dsig.internal, org.apache.xml.security |

- java-saml, java-saml-core プロジェクトからJARファイルを発行する

- 作成したJARファイルをWebプロジェクトのライブラリへ追加する

- OpenSSL を使用してSP自己署名証明書を発行する

- Webプロジェクトへの実装は、sampleプロジェクト内にある jspファイルを使用して実装する




# AppService疎通確認

## App Service on Linux

```Shell
apk update
apk add tcptraceroute
cd /usr/bin
wget http://www.vdberg.org/~richard/tcpping
chmod 755 tcpping
apk add bc

tcpping [IP] [Port]
```

# RunbookのPowerShellによるAppService起動・停止サンプル

## 起動

```PowerShell
$ServicePlanName = ""
$Sku = "P1mv3"
$ResourceGroupName = ""
$AppServiceNames = @(
  "",
  "",
  ""
)
$SlotNames = @(
  "production",
  "dev"
)

$returnCode = 0

# AzureにマネージドIDで接続
Connect-AzAccount -Identity

# App Service Plan スケールアップ
try {
  $servicePlanConf = Get-AzAppServicePlan -ResourceGroupName $ResourceGroupName -Name $ServicePlanName

  if ($servicePlanConf.Sku.Size -eq $Sku) {
    Write-Output "Success: App Service Plan already $Sku"
  } else {
    $servicePlanConf.Sku.Name = $Sku
    $servicePlanConf.Sku.Size = $Sku
    $servicePlanConf | Set-AzAppServicePlan
    Write-Output "Success: App Service Plan scaled up to $Sku"
  }
} catch {
  Write-Error "Failure: App Service Plan scaled up $_"
  $returnCode = 1
}

if ($returnCode -eq 0) {
  # App Serviceを開始
  foreach ($appservicename in $AppServiceNames) {
    foreach ($slotname in $SlotNames) {
      try {
        Start-AzWebAppSlot -ResourceGroupName $ResourceGroupName -Name $appservicename -Slot $slotname
        Write-Output "Success: App Service Start: $appservicename - $slotname"
      } catch {
        Write-Output "Failure: App Service Start: $appservicename - $slotname"
        $returnCode = 2
      }
    }
  }
}

exit $returnCode
```

## 停止

```PowerShell
$ServicePlanName = ""
$Sku = "P1mv3"
$ResourceGroupName = ""
$AppServiceNames = @(
  "",
  "",
  ""
)
$SlotNames = @(
  "production",
  "dev"
)

$returnCode = 0

# AzureにマネージドIDで接続
Connect-AzAccount -Identity

# App Serviceを停止
foreach ($appservicename in $AppServiceNames) {
  foreach ($slotname in $SlotNames) {
    try {
      Stop-AzWebAppSlot -ResourceGroupName $ResourceGroupName -Name $appservicename -Slot $slotname
      Write-Output "Success: App Service Stop: $appservicename - $slotname"
    } catch {
      Write-Output "Failure: App Service Stop: $appservicename - $slotname"
      $returnCode = 1
    }
  }
}

if ($returnCode -eq 0) {
  # App Service Plan スケールダウン
  try {
    $servicePlanConf = Get-AzAppServicePlan -ResourceGroupName $ResourceGroupName -Name $ServicePlanName

    if ($servicePlanConf.Sku.Size -eq $Sku) {
      Write-Output "Success: App Service Plan already $Sku"
    } else {
      $servicePlanConf.Sku.Name = $Sku
      $servicePlanConf.Sku.Size = $Sku
      $servicePlanConf | Set-AzAppServicePlan
      Write-Output "Success: App Service Plan scaled up to $Sku"
    }
  } catch {
    Write-Error "Failure: App Service Plan scaled up $_"
    $returnCode = 2
  }
}

exit $returnCode
```

