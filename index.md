---
title: Motiva — Política de Privacidade
description: Política de privacidade do app Motiva para iOS.
---

# Política de Privacidade — Motiva

[English](en.html)

**Vigência:** 2026-12-04

O Motiva mostra uma frase por dia, no app e no widget. Esta política explica o
que fica no seu iPhone, o que sai dele e para quê.

## Sem conta e sem cadastro

O Motiva não tem contas. Não pedimos nome, email, telefone, data de nascimento
nem qualquer outro dado que identifique você.

## O que fica no seu iPhone

Ficam só no aparelho, compartilhados apenas entre o app e o widget dele:

- os temas e o estilo de leitura que você escolheu e o ícone do app;
- as frases favoritas e o histórico das frases já mostradas;
- as frases baixadas para os próximos dias, que permitem usar o app sem internet;
- se o lembrete diário está ligado e a hora dele.

Nada disso vai para um servidor nosso.

Ouvir a frase usa a voz do próprio iOS, no aparelho. A imagem para compartilhar
também é gerada no aparelho. Se você escolher salvá-la, o iOS pede permissão
para adicionar a imagem às suas Fotos. O app não lê as suas fotos.

O lembrete diário é opcional e só funciona se você permitir as notificações. Os
avisos são agendados no próprio iPhone, sem passar por um servidor.

## O que sai do aparelho

- **API do Motiva**: o app e o widget pedem a frase do dia à nossa API, na
  Amazon Web Services (AWS), informando o tema, a data e o idioma. O pedido não
  leva nenhum identificador seu. Para quem assina o Premium, o widget envia
  também o identificador de compras descrito em *Compras*, só para confirmar a
  assinatura no momento do pedido. A API não grava esse identificador nem o
  registra em log. Os registros técnicos da API (tema, data, idioma, tempo de
  resposta e erros) são apagados depois de 14 dias.
- **Firebase Crashlytics** (Google): quando o app trava, envia um relatório com
  o erro, o modelo do aparelho, a versão do iOS e um identificador de instalação
  gerado pelo app. Usamos para encontrar e corrigir o erro.
- **Firebase Analytics** (Google): coleta dados de uso agregados, como quantas
  vezes o app é aberto, quais telas são vistas e as compras feitas no app, com
  o mesmo identificador de instalação e informações gerais do aparelho. O
  Google também deduz uma localização aproximada, como o país e a cidade, a
  partir do endereço IP. O app não usa os Serviços de Localização do iPhone.
- **RevenueCat**: recebe o identificador de compras e o status da sua
  assinatura. Veja *Compras*.

Os identificadores são gerados pelo app, não são o seu Apple ID e mudam se você
apagar e instalar o app de novo.

## Sem rastreamento e sem anúncios

O Motiva não rastreia você em apps ou sites de outras empresas, não mostra
anúncios e não usa o identificador de publicidade (IDFA). Não vendemos nem
alugamos dados e não os compartilhamos com corretores de dados.

## Compras

A assinatura do Motiva Premium é processada pela Apple. Nunca vemos os seus
dados de pagamento. A Apple informa apenas o status da compra.

As assinaturas são gerenciadas pelo **RevenueCat**, um serviço que registra qual
assinatura uma instalação comprou e se ela continua ativa, que é o que libera o
Premium. Ele recebe um identificador de compras gerado pelo app e nenhum dado de
pagamento.

Você cancela ou altera a assinatura nos Ajustes do iPhone, em
Ajustes › [seu nome] › Assinaturas.

## Seu controle

- **Favoritas**: você remove uma frase das favoritas no próprio app.
- **Tudo**: apagar o app remove do aparelho todos os dados dele, inclusive os do
  widget. Relatórios de erro e de uso já enviados ficam com o Firebase pelo
  prazo de retenção definido pelo Google.

## Crianças

O Motiva não pede dados pessoais a ninguém, e não coletamos intencionalmente
dados de crianças menores de 13 anos.

## Seus direitos

Dependendo de onde você mora, você tem direitos sobre os seus dados pessoais,
por exemplo pela LGPD, no Brasil, ou pelo GDPR, no Espaço Econômico Europeu.
Como o app não tem contas, os únicos dados associados à sua instalação são os de
diagnóstico, de uso e de compra descritos acima. Escreva para o endereço abaixo
para perguntar sobre eles ou pedir que sejam apagados.

## Termos de uso

O Motiva usa o
[Contrato de Licença de Uso Padrão da Apple](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/).

## Mudanças

Se esta política mudar o que é coletado, a data de vigência acima é atualizada e
a mudança é descrita nas notas da versão do app.

## Contato

[motiva@codekoalalabs.app](mailto:motiva@codekoalalabs.app)
