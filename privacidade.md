# Política de Privacidade do Vision

**Português** · [English](privacy)

_Última atualização: 7 de dezembro de 2026_

O Vision é um app de organização financeira pessoal feito por um desenvolvedor independente, a Dungeon Dev Labs. Esta política explica quais dados o app usa e para quê.

## Seus dados financeiros ficam no seu aparelho

Tudo o que você cadastra fica salvo **só no seu celular**, em um banco de dados local:
- baús (suas aplicações);
- aportes e resgates;
- gastos fixos e pagamentos;
- controle de gastos: contas, cartões, lançamentos, categorias, tetos e extratos que você importar;
- empréstimos e parcelas;
- ajustes.

O Vision **não tem conta, login nem servidor próprio**, e o desenvolvedor **não recebe** esses dados. Eles só saem do aparelho nos dois casos opcionais descritos abaixo, que você liga por conta própria: a [IA que você configura](#ia-que-você-configura-opcional) e o [servidor da sua casa](#servidor-da-sua-casa-opcional).

## Notificações do banco (opcional)

Se você liberar o acesso às notificações e escolher o banco de uma conta ou cartão, o Vision lê **só as notificações desse banco** para transformar compras e Pix em lançamentos. As notificações de outros apps são ignoradas na hora. O texto é lido no aparelho e **não é enviado para nenhum lugar**. As que o app não entende ficam numa lista local (as últimas 10), que você pode apagar em Ajustes. Para parar, desligue o acesso do Vision nas configurações de notificação do Android.

## Backup

- **Arquivo:** você pode exportar um arquivo de backup e salvar onde quiser. O Vision não lê nem envia esse arquivo sem a sua ação.
- **O que o backup inclui:** além dos seus dados, o backup (arquivo e Google Drive) guarda as IAs que você cadastrou (nome, endereço, modelo e favoritos), as áreas de dados que você liberou para elas e os interruptores da IA. **A chave da API nunca entra no backup**, nem no backup automático do Android. Ao restaurar, você digita a chave de novo nas IAs que não estavam no aparelho. O histórico do chat também não vai para o backup.
- **Backup automático no Google Drive (opcional):** se você tocar em "Conectar Google Drive", o Vision pede ao Google acesso **só à pasta de dados do próprio app** no seu Drive (escopo `drive.appdata`). Ela fica escondida e só o Vision a vê: o app **não** acessa seus outros arquivos. Uma vez por dia o app salva ali uma cópia dos seus dados, e você pode restaurá-la em outro aparelho. O arquivo fica na **sua** conta Google; o desenvolvedor não tem acesso a ele. Para parar, toque em "Desconectar" ou remova o acesso do Vision em myaccount.google.com/permissions.

O uso de dados recebidos das APIs do Google segue a [Política de Dados do Usuário dos Serviços de API do Google](https://developers.google.com/terms/api-services-user-data-policy), incluindo os requisitos de uso limitado.

## O que o app busca na internet

Fora a IA e o servidor da casa (opcionais, descritos mais abaixo), o Vision usa a internet só para **baixar** informações públicas, sem enviar seus dados:
- **Taxa CDI:** série pública do Banco Central do Brasil (api.bcb.gov.br), usada para calcular o rendimento dos baús.
- **Notícias:** manchetes públicas (RSS) do Valor Econômico e do Money Times. Ao tocar numa notícia, ela abre no seu navegador, no site da fonte.
- **Falas e dragões do mascote:** um arquivo de texto público no GitHub com as frases e os dragões.
- **Modelos de notificação dos bancos:** um arquivo público no GitHub (banks.json) que diz como ler as notificações de cada banco.
- **Comunidade e Reportar:** o app não envia nada. Ao tocar, o Discord abre no navegador ou no app dele, com as regras de privacidade do Discord. "Reportar" copia para a área de transferência a versão do app, a do Android e o modelo do aparelho; você decide se cola.

## IA que você configura (opcional)

O Vision pode conversar com uma IA que você escolhe e configura (por exemplo, uma API de nuvem, como Gemini ou OpenAI, ou um modelo na sua rede local, como o Ollama). Você informa o endereço, a chave e o modelo, no formato OpenAI. Está **desligada por padrão**.

- **O que sai do aparelho:** só os tipos de dado que você liberar na engrenagem do chat (gastos, contas fixas, investimentos, empréstimos, financiamentos, renda e baús). No chat e na categorização, apenas quando você faz uma pergunta ou liga a categorização automática; os outros usos estão abaixo. Sem liberar, o app nem lê esse dado para a IA. Junto vão o texto das suas perguntas e as últimas 20 mensagens da conversa, como contexto. Na primeira pergunta de cada conversa, o começo dela (até 300 caracteres) também vai para a IA, para ela sugerir um apelido.
- **Categorização automática (opcional, exige liberar "Gastos"):** para os lançamentos que ficaram em "Outros", envia só a descrição do lançamento, sem valor, conta ou data. Uma revisão diária envia a descrição e a categoria atual dos lançamentos novos, e só sugere trocas, sem alterar nada sozinha. Se você pedir no chat para revisar categorias, a IA pode trocar as categorias de lançamentos que você não categorizou à mão, e você pode desfazer.
- **Ler documentos com a IA (opcional, cada um com a própria permissão, desligada por padrão):** em prints e fotos de compra (nota, carrinho, etiqueta), o texto é lido no aparelho e **só esse texto** vai para a IA, nunca a imagem. No financiamento, vai só o texto do contrato que está na caixa (colado ou lido das suas fotos). Em "Entender lançamentos com IA", vai só a frase que o app não entendeu.
- **Pedidos que você faz (exigem os dados liberados):** "Posso comprar?" envia o item, o valor, totais do seu período e o objetivo do mês; o Raio-X das Sanguessugas envia nomes, valores e situação das cobranças repetidas; "Analisar com IA" num arquivo importado envia os totais e até 150 das maiores linhas (data, descrição e valor), sem a conta nem o nome do arquivo. O relatório semanal, se você ligar, envia os dados liberados no dia e hora escolhidos.
- **Voz e câmera:** o ditado usa o reconhecimento de voz do Android, e o áudio é tratado pelo serviço de voz do seu aparelho, sob a política dele; o Vision recebe só o texto. A foto da compra é tirada pelo app de câmera, lida no aparelho e apagada em seguida.
- **Para onde vão:** direto do seu aparelho para o endereço que você informou, sem passar por nós. Dali em diante vale a política de privacidade daquele provedor. O desenvolvedor não recebe esses dados. Endereços `http` sem criptografia só são aceitos na rede local; fora dela, só `https`.
- **Exportar:** o botão de exportar monta um texto com os dados liberados e abre o menu de compartilhar do Android. O texto vai para o app que você escolher ali; o Vision não o envia sozinho.
- **Chave e histórico:** a chave da API fica só no seu aparelho. O histórico das conversas também fica só no seu aparelho, em um arquivo privado do app (até 20 conversas, com as últimas 200 mensagens de cada), e não vai para o Google Drive nem para o backup do Android.

## Servidor da sua casa (opcional)

Se você ligar e configurar um servidor (por exemplo, um assistente na sua casa), o Vision envia a ele avisos e um resumo. Está **desligado por padrão** e só funciona depois que você informa o endereço e a chave. Endereços `http` só são aceitos na rede local; fora dela, só `https`.
<!-- Revisar: o código aceita https para qualquer host; "servidor da casa" é o uso previsto, não uma restrição. -->

- **Avisos:** conta fixa perto de vencer ou vencida (o nome da conta, sem valor; contas marcadas como sensíveis vão só como "Uma conta") e fatura de cartão que fechou (nome do cartão e total).
- **Resumo:** mês, saldo, gasto do mês, uso dos tetos por categoria e as próximas contas fixas (nome, vencimento e valor; as sensíveis vão sem nome e sem valor).
- **Quando:** na rotina diária das 6h30, ao abrir o app e quando você altera gastos fixos ou pagamentos.
- A chave fica só no seu aparelho e não vai para o backup. Para parar, desligue o servidor nos Ajustes. O desenvolvedor não recebe nada disso.

## Vídeos tutoriais (YouTube)

O app baixa do GitHub a lista de vídeos. Um vídeo toca no player incorporado do YouTube, dentro do app: nessa tela o Google pode coletar dados como o endereço IP e informações do aparelho, conforme a [Política de Privacidade do Google](https://policies.google.com/privacy). Nenhum dado financeiro seu é enviado.

## Anúncios (Google AdMob)

Algumas telas mostram um anúncio do Google AdMob, e você pode, se quiser, assistir a um vídeo para liberar um dragão.

Para exibir e medir anúncios, o Google pode coletar dados do aparelho, como o identificador de publicidade, o endereço IP e informações de interação com o anúncio, conforme a [Política de Privacidade do Google](https://policies.google.com/privacy) e [como o Google usa dados dos apps parceiros](https://policies.google.com/technologies/partner-sites).

Você pode redefinir ou desativar o identificador de publicidade nas configurações do Android. Onde a lei exige, por exemplo na União Europeia, o app pede seu consentimento antes de mostrar anúncios personalizados.

## Digital ou PIN

Se você ativar o bloqueio, o Vision usa a biometria ou o PIN do próprio Android. O app só recebe "liberado" ou "não liberado"; sua digital nunca chega ao app.

## Notificações

O app envia notificações locais com o rendimento do dia, lembretes de gastos fixos, parcelas e faturas, e avisos de teto de gastos. Elas são geradas no próprio aparelho, sem servidor.

## Apoio via Pix

A área "Apoie o Vision" só copia a chave Pix do desenvolvedor. A transferência é feita no app do seu banco, e o Vision não tem acesso a ela.

## Crianças

O Vision não é direcionado a menores de 13 anos.

## Seus direitos (LGPD)

Como os seus dados financeiros ficam só no seu aparelho, você tem controle total sobre eles:
- para apagá-los, desinstale o app ou limpe os dados dele nas configurações do Android;
- o histórico do chat com a IA pode ser apagado em "Limpar todas as conversas", na engrenagem do chat (ou conversa por conversa, no menu de histórico);
- a chave da API é apagada ao excluir a IA nos Ajustes ou ao limpar os dados do app;
- o que já foi enviado a um provedor de IA ou ao seu servidor segue a política deles; para apagar lá, use as opções do próprio provedor;
- o backup do Google Drive some ao remover o acesso do Vision na sua conta Google;
- sobre os dados de anúncios, veja as opções do Google acima.

## Contato

Dúvidas: **luidy.moura.dev@gmail.com**
