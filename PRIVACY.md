<div align="center">

# 🛡️ Política de Privacidade — Supremacy Ally

<sub>Última atualização: dezembro de 2026 · Versão beta</sub>

</div>

Esta política explica, em linguagem simples, quais dados o **Supremacy Ally** usa, onde eles ficam e como você controla tudo. O Ally foi feito para que **o máximo possível fique no seu computador**.

---

## 1. O que fica no seu PC

Ficam salvos **somente no seu computador**:

- Histórico de conversas, atividades e transcrições de voz;
- Notas, tarefas, rotinas e lembretes;
- Configurações, tema, ícones e preferências;
- A lista de pastas que você liberou e as permissões que você concedeu;
- Suas **chaves de API** e a chave da conta Supremacy, guardadas **criptografadas** com a proteção do próprio Windows (DPAPI).

Você pode apagar tudo isso quando quiser em **Configurações → Privacidade → Apagar dados locais**, ou desinstalando o app.

## 2. O que sai do seu PC, e só quando precisa

| Situação | Para onde vai | O que vai |
|---|---|---|
| Você conversa ou dá um comando | O provedor de IA que **você escolheu** (Supremacy, Gemini, OpenAI ou outro) | A mensagem e o contexto necessário para responder |
| Você usa IA local (Ollama, LM Studio) | **Nada sai do PC** | — |
| Você fala com o Ally | O provedor de voz escolhido | O áudio do comando |
| Você usa voz offline (Parakeet) | **Nada sai do PC** | — |
| Você pede uma ação que precisa ver a tela | O provedor de IA escolhido | A captura de tela daquela ação |
| Você conecta uma integração (Spotify, Notion, GitHub…) | O serviço que você conectou | Só o necessário para a ação pedida |

Capturas de tela **nunca** são enviadas em segundo plano: só quando você pede algo que depende delas.

## 3. Conta Supremacy e beta fechada

Para liberar o acesso à beta, o Ally conversa com o servidor da Supremacy (`api.supremacyhub.site`) e envia:

- O **código de convite** ou a confirmação da sua conta Supremacy;
- Um **identificador do dispositivo** gerado a partir de um código aleatório (hash irreversível, sem nome, e-mail ou arquivos);
- A licença da beta, renovada a cada poucos dias.

Quando você usa **"Tenho plano Supremacy"**, o site cria uma chave própria chamada *Supremacy Ally* na sua conta. Você pode revogá-la a qualquer momento no painel do Jarvis, e o Ally perde o acesso na hora.

O endereço IP das requisições é usado apenas para **limitar abusos** (proteção contra excesso de requisições) e não é vendido nem usado para publicidade.

## 4. Estatísticas anônimas

**Vêm desligadas.** Se você ligar em Configurações → Privacidade, enviamos apenas números de uso agregados (por exemplo: quantas vezes um recurso foi aberto). **Nunca** conversas, arquivos, senhas, áudio ou capturas de tela.

### Relatórios de erro

A partir da versão 0.9.7 do PC, os relatórios de erro também **vêm desligados**. Se você ligar, vão só o erro, o ponto do código, a versão do Ally e a do sistema. Antes de enviar, o app tira chaves, e-mails, endereços de rede e o seu nome das pastas. Em **Relatar problema**, vai o texto que você escrever e o contato, se você quiser dar um. O endereço IP não é gravado, e os relatórios somem 180 dias depois da última vez que o erro aconteceu.

## 5. Ally Mobile e Ally Connect

No aplicativo para Android:

- **Conversas, notas e preferências** ficam no celular, e o backup automático do Android fica desligado para elas. Desinstalar o app apaga tudo;
- **Chaves de API** ficam no cofre do próprio Android;
- **Microfone e câmera** só funcionam quando você usa. Na chamada com a câmera ligada, as imagens vão para o provedor de IA escolhido, para ele poder responder;
- **Para você** lê sites de notícias públicos, e os assuntos que você escolheu vão para o provedor de IA separar o que interessa.

Quando você conecta o celular ao PC, os dados trocados (pedidos, agenda, notas e, se você pedir, a configuração da IA) vão **cifrados de ponta a ponta**. Na mesma rede, eles vão direto de um para o outro. Fora de casa, passam pelo servidor da Supremacy, que não consegue ler o conteúdo. Você pode desligar o uso fora de casa ou remover o celular em **Configurações → Ally Connect**.

## 6. Serviços de terceiros

Ao usar um provedor externo de IA, voz ou integração, os dados enviados a ele também seguem os termos e a política de privacidade desse provedor. Escolha provedores em que você confia, ou use as opções locais.

## 7. Seus direitos

Você pode, a qualquer momento:

- **Ver e apagar** seus dados locais pelo próprio app;
- **Revogar** a chave do Ally no painel do Jarvis;
- **Desligar** permissões, integrações e estatísticas;
- Pedir informações ou a exclusão dos dados da beta guardados no servidor (convite e ativação), pelo [Discord da Supremacy](https://supremacyhub.site).

Tratamos os dados de acordo com a **Lei Geral de Proteção de Dados (LGPD — Lei 13.709/2018)**.

## 8. Mudanças nesta política

Podemos atualizar esta política em novas versões. A data no topo mostra a última atualização, e mudanças importantes serão avisadas no app ou no repositório.

---

<div align="center"><sub>Veja também os <a href="TERMS.md">Termos de Uso</a> · <a href="README.md">Voltar ao início</a></sub></div>
