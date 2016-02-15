Crie seu [[Ambiente de Desenvolvimento Android]].

Certifique-se de que você está usando a versão mais recente do Sneer:
- [Versão do Play store](https://play.google.com/store/apps/details?id=sneer.main) para seu dispositivo.
- [Ultimo APK](https://github.com/sneerteam/sneer/releases/latest) para seu emulador.

Crie ou abra o aplicativo Android que você deseja melhorar com as features soberanas.

###Arquivo AndroidManifest.xml
Adicione esta linha a sessão do aplicativo:
```
<meta-data android:name="SneerApp" android:value=""/>
```
Certifique-se que todas as atividades a serem lançadas dentro das conversas do Sneer serão parecidas com isso:
```
    <activity
        android:name=".MyActivity"
        android:excludeFromRecents="true"
        android:exported="true">
        ...
    </activity>
```

###APIs
Escolha o que você quer que cada Atividade faça:
- envies [Mensagens de texto](Text Message API)
- Hospede [[Partner Sessions]] interativas

###Execute
Execute seu aplicativo em um dispositivo com o Sneer instalado. O Sneer irá detectá-lo automaticamente e adicionar a atividade a lista de conversas do aplicativo. Sua atividade sera iniciada quando o usuário tocá-la.

###Seja visto
Publique seu aplicativo na play store com a palavra "SneerApp" na descrição. ele será mostrado [nesta lista](https://play.google.com/store/search?q=SneerApp) quando os usuário clicarem no botão "Find Apps" no Sneer.

Vise aplicativos simples e incríveis.