###Android Studio
* Por favor certifique-se de seguir nosso tutorial de instalação [[Ambiente de Desenvolvimento Android]].

###Android SDK Build Tools
* Abra o SDK Manager utilizando o botão do menu no Android Studio
* Selecione e instale a revisão 23.0.1 do "Android SDK Build-tools";

###Leiningen
* Instale-o aqui: http://leiningen.org/#install

###Sneer
* Clone o [repositório do Sneer](https://github.com/sneerteam/sneer).
* No diretório do sneer execute:
   * ```./reset-environment-skummet.sh``` (para executálo no Windows, use o Git Shell que vem com o Github para Windows)
*  Importe os projetos no Android Studio
  *  Use a opção Quick Start "Open Non-Android Studio Project" ou selecione File > Import Project...
  *  Importe build.gradle na pasta do sneer/android.
* **Escolha "android-main" Run Configuration.**

![](http://i.imgur.com/eBmWESf.png)
* **Execute o Sneer em um emulador, como o [Genymotion](https://www.genymotion.com) usando Android API 16 ou superior.**
 * clique em "run" ou pressione Shift+F10.
![](http://i.imgur.com/q9UtHuZ.png)
 * selecione um emulador ativo ou lance um.
![](http://i.imgur.com/xMlKWSQ.png)

Pronto:    
![](http://i.imgur.com/21noQEs.png)