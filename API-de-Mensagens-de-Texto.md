Esta é uma API livre de dependências de uma linha:
```
    startService(getIntent().<Intent>getParcelableExtra("SEND_MESSAGE").setAction("Your message!"));
```
Para enviar uma mensagem de texto na conversa Sneer, chame a linha a cima da sua atividade.

###Importante
Remova a seguinte linha do seu arquivo AndroidManifest.xml porque a linha acima irá causar uma exceção se sua atividade for lançada de fora do Sneer pelo Android launcher regular:
```
    <category android:name="android.intent.category.LAUNCHER" />
```
