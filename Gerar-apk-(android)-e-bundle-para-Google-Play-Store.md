Fonte:
https://docs.expo.dev/archive/classic-updates/building-standalone-apps/

https://docs.expo.dev/build/setup/

--- --- --- --- --- --- --- --- ---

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

Instalar o pacote:

`npm install -g eas-cli`

Executar o comando de configuração do eas:

`eas build:configure`

Executar o comando no terminal: (para Android)

`eas build --platform android`

Executar o comando no terminal: (para IOS)

`eas build --platform ios`
