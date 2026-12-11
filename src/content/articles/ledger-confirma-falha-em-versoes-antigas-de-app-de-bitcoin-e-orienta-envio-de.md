---
title: "Ledger confirma falha em versões antigas de app de Bitcoin e orienta envio de fundos Taproot"
description: "A Ledger confirmou uma brecha de segurança em versões antigas do seu aplicativo de Bitcoin e recomendou que usuários de endereços Taproot atualizem o software e movimentem seus saldos."
seoTitle: "Ledger alerta para falha no app e pede resgate de Taproot"
seoDescription: "Ledger confirma vulnerabilidade em versões antigas do aplicativo de Bitcoin e recomenda que usuários de endereços Taproot transfiram seus ativos."
pubDate: 2026-12-11T12:50:54-03:00
author: redacao
category: bitcoin
tags: ["Ledger", "Bitcoin", "Taproot", "segurança", "autocustódia"]
type: noticia
image: "/images/noticias/ledger-confirma-falha-em-versoes-antigas-de-app-de-bitcoin-e-orienta-envio-de.webp"
imageAlt: "Imagem ilustrativa: Cryptocurrency transaction"
imageCredit: "Imagem por Mikael Häggström (CC0), via Wikimedia Commons"
imageSource: "https://commons.wikimedia.org/w/index.php?curid=66043104"
imageLicenseUrl: "https://creativecommons.org/publicdomain/zero/1.0/deed.en/"
sources:
  - title: "Ledger Confirms Taproot Flaw in Older Bitcoin App, Urges Users to Move Funds Today"
    url: "https://decrypt.co/384994/ledger-users-urged-to-move-taproot-bitcoin-after-researcher-flags-key-exposure-flaw"
    publisher: "Decrypt"
    accessed: 2026-12-11
  - title: "Ledger confirms flaw in older Bitcoin app versions, urges affected Taproot users to move funds today"
    url: "https://theblock.co/news/business/2026-12-11-ledger-confirms-flaw-in-older-bitcoin-app-versions-urges-affected-taproot-users-to-move-funds-today-454711"
    publisher: "The Block"
    accessed: 2026-12-11
draft: false
generatedBy: "gemini:gemini-3.8-flash"
reviewed: true
---
A fabricante de carteiras físicas Ledger confirmou, nesta sexta-feira (11 de dezembro de 2026), a existência de uma vulnerabilidade de segurança em versões antigas de seu aplicativo de Bitcoin. A empresa e especialistas em segurança orientaram os usuários que movimentaram fundos por meio de endereços Taproot a atualizar os aparelhos e transferir suas moedas imediatamente para novos endereços seguros.

## Detalhes da falha e endereços afetados

A questão veio a público após relatos do pesquisador Robert Clarke, cofundador do projeto Qbit e do marketplace Satflow. Clarke afirmou ter auxiliado usuários cujos endereços do tipo Taproot — formato introduzido no [Bitcoin](/noticias/como-funciona-o-bitcoin) em 2021 e identificado pelo prefixo "bc1p" — foram esvaziados, enquanto outros endereços vinculados à mesma frase de recuperação mantiveram seus saldos intocados.

Segundo o pesquisador, o problema atinge dispositivos que utilizam versões de software anteriores à 2.6.0 do aplicativo de Bitcoin da Ledger. Clarke destacou que a chave privada específica do endereço Taproot poderia ser exposta sob certas condições de uso, embora a frase semente (o conjunto mestre de palavras de recuperação) não tenha sido comprometida.

De acordo com uma análise divulgada pela Galaxy Research, a fragilidade técnica está relacionada à forma como o software antigo da Ledger gerava os *nonces* — valores numéricos descartáveis e aleatórios exigidos em cada assinatura digital. A empresa de pesquisa calculou que o risco se manifesta principalmente em endereços que assinaram cerca de 55 ou mais entradas de transações. No ecossistema como um todo, foram mapeados cerca de 52.000 endereços nesse perfil, que somavam 1.211 BTC (aproximadamente US$ 58 milhões na cotação citada pelo estudo), incluindo assinaturas feitas por qualquer tipo de carteira.

Entre 1º e 10 de dezembro, a Galaxy Research identificou 22 endereços que foram esvaziados de forma compatível com a falha, somando um total de 1,1 BTC drenado. A empresa ressaltou que os dados da rede não indicam a identidade de quem efetuou os saques.

## Correção e orientações para usuários

Em declaração ao veículo Decrypt, a Ledger confirmou que existia "uma potencial rota de exploração na implementação do Bitcoin Taproot para assinatura em algumas versões mais antigas do aplicativo de Bitcoin". A fabricante comunicou que a versão 2.6.0 do aplicativo, lançada em novembro de 2026 como atualização preventiva, corrigiu essa rota e adequou a criação de assinaturas às especificações padrão recomendadas pelo próprio Taproot.

A Galaxy Research pontuou que o problema é exclusivo do aplicativo da Ledger, não representando uma falha no protocolo da rede ou no padrão Taproot em si. Nenhum outro software ou dispositivo de assinatura foi apontado com a mesma vulnerabilidade.

Para investidores que realizam [autocustódia](/noticias/o-que-e-autocustodia) com equipamentos da marca, o procedimento recomendado é aplicar a atualização do sistema operacional do aparelho e do aplicativo de Bitcoin para as versões mais recentes. Em seguida, a instrução é movimentar os saldos de endereços Taproot para um novo endereço. Clarke informou que pretende publicar uma análise técnica detalhada da vulnerabilidade após conceder tempo para a migração dos usuários.
