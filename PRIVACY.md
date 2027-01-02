<div align="center">

# 🛡️ Política de Privacidade — Supremacy Ally

<sub>Última atualização: dezembro de 2026</sub>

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

O que é de dinheiro e de saúde fica cifrado. **Atualizar o Ally não apaga nada disso.**

## 2. O que sai do seu PC, e só quando precisa

| Situação | Para onde vai | O que vai |
|---|---|---|
| Você conversa ou dá um comando | O provedor de IA que **você escolheu** (Supremacy, Gemini, OpenAI ou outro) | A mensagem e o contexto necessário para responder |
| Você usa IA local (Ollama, LM Studio) | **Nada sai do PC** | — |
| Você fala com o Ally | O provedor de voz escolhido | O áudio do comando |
| Você usa voz offline (Parakeet) | **Nada sai do PC** | — |
| Você pede uma ação que precisa ver a tela | O provedor de IA escolhido | A captura de tela daquela ação |
| Você abre a letra de uma música | Um serviço público de letras | O nome da música e do artista |
| Toca algo no navegador, com a música na ilha ligada | **Nada sai do PC** | O Ally procura o título no histórico do próprio navegador para mostrar o ícone do site |
| Você conecta uma integração (Spotify, Notion, GitHub…) | O serviço que você conectou | Só o necessário para a ação pedida |

Capturas de tela **nunca** são enviadas em segundo plano: só quando você pede algo que depende delas.

## 3. Conta Supremacy ou o seu provedor

Você usa o Ally com uma **conta Supremacy**, com ou sem plano, ou com o **seu próprio provedor de IA**. Não é preciso convite.

**Com a conta Supremacy**, o Ally conversa com o nosso servidor (`api.supremacyhub.site`):

- O site cria uma chave própria chamada *Supremacy Ally* na sua conta. Você pode revogá-la quando quiser no painel do Jarvis;
- O PC envia um **identificador do dispositivo**, feito de um código aleatório (hash irreversível, sem nome, e-mail ou arquivos);
- Cada pedido passa pelo servidor, que confere os créditos e chama a IA. Fica guardado o consumo;
- **Conversas em todos os aparelhos:** para as conversas aparecerem iguais no PC, no celular e no site, o texto delas fica na sua conta Supremacy, inclusive o das respondidas por outra IA, e sai de lá 30 dias depois do último uso. Fotos e arquivos não vão. Apagar em um aparelho apaga em todos, e dá para desligar em **Configurações → Privacidade** no PC e em **Ajustes** no celular.
- **Foguinho e ranking (celular):** só se você convidar ou aceitar um amigo, ou ligar o ranking, vão os dias em que você fez missões e quantas, nunca quais. O amigo vê o seu nome, a sua foto e se você já fez algo no dia. No ranking, quem também ligou vê os seus pontos. Sem amigos, convite aberto ou ranking, esses dias são apagados;
- **Denunciar e apagar a conta:** denunciar uma resposta envia à Supremacy só aquela resposta e o motivo. Para apagar a conta inteira, use **Conta → Apagar a conta** no PC, **Perfil → Apagar a conta** no celular ou [supremacyhub.site/excluir-conta](https://supremacyhub.site/excluir-conta): você tem 7 dias para desistir, e registros de compra ficam, sem o seu nome, pelo tempo que a lei pede.

**Com o seu próprio provedor**, os pedidos vão direto do seu aparelho para ele e não passam pela Supremacy.

O endereço IP das requisições é usado apenas para **limitar abusos** (proteção contra excesso de requisições) e não é vendido nem usado para publicidade.

## 4. Estatísticas anônimas

**Vêm ligadas em novas instalações do aplicativo de PC.** Você pode desligar em Configurações → Privacidade. Enviamos apenas números de uso agregados (por exemplo: quantas vezes um recurso foi aberto). **Nunca** conversas, arquivos, senhas, áudio ou capturas de tela.

**No celular, também vêm ligadas**, e o app avisa antes de enviar qualquer coisa. Você pode desligar no aviso ou em Ajustes. Vão só números de uma lista fechada: dias de uso, áreas abertas, quantas missões foram feitas no dia (nunca quais), a faixa da sequência, se houve passeio ou desafio e quais avisos do dia estão ligados. Vão com um código aleatório, trocado a cada 90 dias, e em **Ajustes** dá para apagar o que já foi enviado.

### Relatórios de erro

A partir da versão 0.9.7 do PC, os relatórios de erro também **vêm desligados**. Se você ligar, vão só o erro, o ponto do código, a versão do Ally e a do sistema. Antes de enviar, o app tira chaves, e-mails, endereços de rede e o seu nome das pastas. Em **Relatar problema**, vai o texto que você escrever e o contato, se você quiser dar um. O endereço IP não é gravado, e os relatórios somem 180 dias depois da última vez que o erro aconteceu.

## 5. Ally Mobile e Ally Connect

No aplicativo para Android:

- **Conversas, notas, contas, cozinha, treino, memórias e preferências** ficam no celular. Atualizar o app não apaga nada. O backup automático do Android fica desligado, e desinstalar o app apaga tudo;
- O que é de dinheiro, de alergia e da ficha de saúde fica **cifrado**;
- **Cérebro:** o Ally pode aprender o que você conta nas conversas. Ele não guarda saúde nem dinheiro sem você pedir, e dá para ver, corrigir, apagar e desligar;
- **Ilha por cima dos outros apps:** vem desligada. Com a música ligada, o Android pede o acesso às notificações, usado só para ver a música, os timers e os avisos do próprio Ally. Para mostrar a letra, o nome da música e o do artista são consultados no lrclib.net, e dá para desligar. Os avisos dos outros apps não são guardados nem enviados. A palavra de ativação também vem desligada;
- **Aparelhos da casa** são controlados direto do celular, e os acessos ficam cifrados;
- **Chaves de API** ficam no cofre do próprio Android;
- **Microfone e câmera** só funcionam quando você usa. Na chamada com a câmera ligada, as imagens vão para o provedor de IA escolhido, para ele poder responder;
- **Para você** lê sites de notícias públicos, e os assuntos que você escolheu vão para o provedor de IA separar o que interessa.

Quando você conecta o celular ao PC, os dados trocados (pedidos, agenda, notas, contas, cozinha, treino, rotinas, memórias que não são sensíveis, textos copiados, estatísticas de uso do Ally no celular e, se você pedir, a configuração da IA, os aparelhos da casa e o tempo de uso dos aplicativos do celular) vão **cifrados de ponta a ponta**. Na mesma rede, eles vão direto de um para o outro. Fora de casa, passam pelo servidor da Supremacy, que não consegue ler o conteúdo. O tempo dos aplicativos vem desligado e, em **Perfil → Estatísticas**, dá para parar de mostrar as estatísticas do celular no PC, o que também apaga as que já estavam lá. Você pode desligar o uso fora de casa ou remover o celular em **Configurações → Ally Connect**.

## 6. Serviços de terceiros

Ao usar um provedor externo de IA, voz ou integração, os dados enviados a ele também seguem os termos e a política de privacidade desse provedor. Escolha provedores em que você confia, ou use as opções locais.

## 7. Seus direitos

Você pode, a qualquer momento:

- **Ver e apagar** seus dados locais pelo próprio app;
- **Revogar** a chave do Ally no painel do Jarvis;
- **Desligar** permissões, integrações e estatísticas;
- Pedir informações ou a exclusão dos dados guardados no servidor.

Tratamos os dados de acordo com a **Lei Geral de Proteção de Dados (LGPD — Lei 13.709/2018)**.

A LGPD prevê direitos como acesso, correção e exclusão de dados e revogação do consentimento. Para exercer seus direitos ou tirar dúvidas sobre seus dados, escreva para <suporte@supremacyhub.site>.

## 8. Mudanças nesta política

Podemos atualizar esta política em novas versões. A data no topo mostra a última atualização, e mudanças importantes serão avisadas no app ou no repositório.

---

<div align="center"><sub>Veja também os <a href="TERMS.md">Termos de Uso</a> · <a href="README.md">Voltar ao início</a></sub></div>
