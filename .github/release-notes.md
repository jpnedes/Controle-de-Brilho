**Controle de Brilho** para Windows 64 bits. Não precisa instalar Python.

### Correções
- **Um monitor parava de responder** até reiniciar o programa (por exemplo, depois de entrar em suspensão, ser desligado e religado ou trocar de entrada). Agora o programa reconecta sozinho e repete o ajuste.
- **Monitor lento no boot ficava de fora:** ao iniciar com o Windows, se um monitor demorasse a responder, ele não era incluído na sessão. Agora o programa continua procurando por cerca de 2 minutos e adiciona o monitor assim que ele responde.
- Se um monitor não responder mesmo após reconectar, aparece um **aviso na bandeja**, em vez de a falha passar despercebida.

### Novidades
- Item **Detectar monitores novamente** no menu da bandeja.

### Instalação
1. Use **Sair** no menu da bandeja, se o programa estiver aberto.
2. Baixe o **`ControleBrilho.zip`** abaixo e substitua o `ControleBrilho.exe`. Suas configurações são mantidas.
3. Abra o programa de novo.

Se aparecer o aviso do SmartScreen, clique em **Mais informações → Executar assim mesmo**. O executável não é assinado digitalmente.

Veja o [README](https://github.com/jpnedes/controle-de-brilho#readme) para a solução de problemas.
