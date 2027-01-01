# Instalar o Ally

[← Voltar para a página do Ally](../README.md)

**[Windows](#windows)** · **[Android](#android)** · **[Conferir o arquivo](#conferir-o-arquivo-baixado)** · **[Ligar o celular ao PC](#ligar-o-celular-ao-pc)** · **[Problemas](#solução-de-problemas)**

## Windows

1. **[Baixe o instalador](https://github.com/SupremacyGG/Ally/releases/latest)**: em *Assets*, clique em `Supremacy.Ally.Setup.exe`.
2. **[Confira o arquivo](#conferir-o-arquivo-baixado)** antes de abrir. Leva um minuto.
3. Abra o instalador. O Windows pode mostrar o aviso **"O Windows protegeu o computador"** (SmartScreen). Ele aparece porque o instalador do Ally não tem um certificado de assinatura pago, e o Windows ainda não conhece o arquivo.
   - Se o código conferiu e você baixou desta página, a escolha é sua: clique em **Mais informações → Executar assim mesmo** para continuar, ou feche o aviso para não instalar.
   - Se o código não conferiu, ou se o antivírus disser que encontrou uma ameaça, não abra o arquivo e [fale com a gente](https://github.com/SupremacyGG/Ally/issues).
4. O Ally abre sozinho no fim e aparece no topo da tela.

> Não desligue o SmartScreen nem o antivírus para instalar o Ally. Em alguns PCs com Windows 11, o Controle Inteligente de Aplicativos bloqueia o instalador sem dar a opção de continuar. Nesse caso, deixe a proteção ligada e fale com a gente.

| | Mínimo | Recomendado |
|---|---|---|
| Sistema | Windows 10 64 bits | Windows 11 |
| Memória | 8 GB | 16 GB (32 GB para IA local) |
| Internet | Para IA na nuvem e para entrar na conta | |
| Opcional | Microfone para voz | Placa de vídeo para IA local |

## Android

Precisa de Android 7 ou mais novo, 64 bits.

1. No celular, **[baixe o APK](https://github.com/SupremacyGG/Ally/releases/latest/download/Ally.Mobile.apk)** e abra o arquivo.
2. O Android pede para liberar a instalação por esse navegador. Permita só para ele, volte e toque em **Instalar**.
3. Entre com a sua conta Supremacy ou use a sua própria chave de IA.

O APK oficial é sempre o deste repositório. O certificado dele tem este SHA-256:

```
43de1ddba8a73025b650b20380a019dc9f8807b2a6cdd7d3409bbfaba1aa2580
```

## Conferir o arquivo baixado

Cada versão traz um código, chamado SHA-256, que funciona como a impressão digital do arquivo. Se o arquivo mudar, o código muda.

1. Abra o código publicado: **[do instalador para Windows](https://github.com/SupremacyGG/Ally/releases/latest/download/Supremacy.Ally.Setup.exe.sha256.txt)** ou **[do APK para Android](https://github.com/SupremacyGG/Ally/releases/latest/download/Ally.Mobile.apk.sha256.txt)**. É a sequência de 64 letras e números antes do nome do arquivo.
2. No menu Iniciar do Windows, digite **PowerShell** e abra.
3. Cole o comando abaixo e aperte Enter:

   ```powershell
   (Get-FileHash "$HOME\Downloads\Supremacy.Ally.Setup.exe" -Algorithm SHA256).Hash
   ```

   Se você salvou em outra pasta ou o arquivo ficou com outro nome, como `Supremacy.Ally.Setup (1).exe`, troque o que está entre aspas. Para conferir o APK, faça o mesmo com o arquivo baixado no PC.
4. Compare os dois códigos. Letras maiúsculas ou minúsculas não fazem diferença; todo o resto precisa ser igual.

**Se for diferente, não abra o arquivo.** Apague, baixe de novo por esta página e confira outra vez, porque o download pode ter falhado ou uma versão nova pode ter saído nesse meio-tempo. Se continuar diferente, não instale e [avise a gente](https://github.com/SupremacyGG/Ally/issues), dizendo a versão e de onde você baixou.

O código igual mostra que o seu arquivo é o mesmo que está publicado aqui. Ele não substitui o antivírus.

## Ligar o celular ao PC

1. No PC, abra **Configurações → Ally Connect** e clique em **Conectar meu celular**.
2. No celular, abra **Meu PC** e leia o código, com os dois no mesmo Wi-Fi. Com **Fora de casa** ligado no PC, o celular pode estar em outra rede.
3. Confira se o número é igual nas duas telas e clique em **Permitir**.

Para ver e controlar a tela do PC pelo celular, ligue essa opção na mesma área do PC. Ela vem desligada.

## Solução de problemas

| Problema | O que fazer |
|---|---|
| "O Windows protegeu o computador" | [Confira o arquivo](#conferir-o-arquivo-baixado). Se o código for igual, clique em **Mais informações → Executar assim mesmo**. |
| A página de conexão não confirma | Entre na sua conta pelo botão **Entrar com Discord** na própria página e confirme de novo. O código vale 10 minutos. |
| O Ally não ouve a palavra de ativação | Confira a permissão de microfone em *Configurações → Permissões* e o dispositivo em *Configurações → Voz*. |

Não resolveu? Abra uma **[issue](https://github.com/SupremacyGG/Ally/issues)** ou fale com a gente no **[Discord](https://discord.gg/uEuBmPuXUQ)**.
