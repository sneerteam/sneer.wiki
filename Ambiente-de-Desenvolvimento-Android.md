###Android Studio
* Baixe e instale o [Oracle JDK version 7+](http://www.oracle.com/technetwork/java/javase/downloads/index.html). Não use OpenJDK porque o Android Studio ficará muito lento e buggy.
* [Defina a variável de ambiente JAVA_HOME](https://www.google.com.br/search?q=java_home+setting).
* Importante para usuários Linux: Quando definir as variáveis de ambiente, use [variáveis de ambiente system-wide](https://help.ubuntu.com/community/EnvironmentVariables#System-wide_environment_variables).
* Baixe e instale o [Android Studio](http://developer.android.com/sdk/index.html) incluindo o Android SDK.
* Defina as variáveis de ambiente:
        
          Mac OS X:
           ANDROID_HOME=<Android SDK install path>
           PATH=${PATH}:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools
          Linux:
           ANDROID_HOME=<Android SDK install path>
           PATH=${PATH}:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools
          Windows:
           ANDROID_HOME=<Android SDK install path>
           PATH=%PATH%;%ANDROID_HOME%\tools;%ANDROID_HOME%\platform-tools

###Android Emulator

* Instale o emulador [Genymotion](https://www.genymotion.com/#!/download). É mais fácil de usar e trabalha melhor do que os Android Virtual Devices (AVDs) incluídos no Android Studio.

* Crie um ou mais dispositivos Genymotion definindo a API do Android para nível 16 ou superior.

* Inicie o(s) dispositivo(s) Genymotion que você criou. Esses dispositivoes estarão disponíveis automáticaments no Android Studio quando lançar os Android apps.

* Crie um novo, vázio Android Studio app project from a partir dos templates disponíveis e execute-o apenas para se certificar de que está tudo funcionando.

###Opicionalo: Google Play Services como Maps
O Sneer roda sem o Google Play Services. Se você quer utilizar um aplicativo utliziando-os, siga [[Siga estas instruções|Using Google Play Services such as Maps]].