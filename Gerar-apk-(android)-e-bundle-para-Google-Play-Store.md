Fonte: https://docs.expo.dev/archive/classic-updates/building-standalone-apps/

Após configurar o arquivo app.json:

`
{
  "expo": {
    "name": "Your App Name",
    "icon": "./path/to/your/app-icon.png",
    "version": "1.0.0",
    "slug": "your-app-slug",
    "ios": {
      "bundleIdentifier": "com.yourcompany.yourappname",
      "buildNumber": "1.0.0"
    },
    "android": {
      "package": "com.yourcompany.yourappname",
      "versionCode": 1
    }
  }
}
`

Executar o comando no terminal: (apenas gera o apk release)

`expo build:android -t apk`

Para gerar o pacote a ser publicado na Google Play Store:

`expo build:android -t app-bundle`
