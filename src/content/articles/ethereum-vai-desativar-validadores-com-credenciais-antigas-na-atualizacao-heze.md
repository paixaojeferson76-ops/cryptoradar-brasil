---
title: "Ethereum vai desativar validadores com credenciais antigas na atualização Heze"
description: "A Fundação Ethereum informou que a atualização Heze rejeitará novos validadores com credenciais 0x00. Operadores atuais terão até o fork Izar para migrar seus fundos."
seoTitle: "Ethereum desativará validadores 0x00 a partir de 2027"
seoDescription: "Ethereum rejeitará novos validadores com credenciais 0x00 na atualização Heze. Depósitos não migrados poderão ser travados no fork Izar."
pubDate: 2027-01-01T04:40:19-03:00
author: redacao
category: ethereum
tags: ["ethereum", "validadores", "atualização heze", "staking", "criptografia"]
type: noticia
image: "/images/noticias/ethereum-vai-desativar-validadores-com-credenciais-antigas-na-atualizacao-heze.webp"
imageAlt: "Imagem ilustrativa: Free computer server room image"
imageCredit: "Imagem (CC0), via Rawpixel"
imageSource: "https://www.rawpixel.com/image/5912401/image-public-domain-black-technology"
imageLicenseUrl: "https://creativecommons.org/publicdomain/zero/1.0/"
sources:
  - title: "0x00 Validators Are Going Away, Starting with Heze"
    url: "https://blog.ethereum.org/en/2026/12/31/disallow-new-0x00-validators"
    publisher: "Ethereum Foundation Blog"
    accessed: 2027-01-01
draft: false
generatedBy: "gemini:gemini-3.8-flash"
reviewed: true
---
A Fundação Ethereum anunciou que a [rede blockchain](/noticias/o-que-e-blockchain) deixará de registrar novos validadores que utilizem o formato de credenciais de retirada 0x00. A alteração está programada para entrar em vigor com a atualização Heze na camada de consenso, prevista para ocorrer em 2027. Depósitos que tentarem configurar esse modelo antigo serão ignorados pelo protocolo, e as moedas enviadas não poderão ser recuperadas.

## Funcionamento da proposta EIP-8365

A desativação inicial foi estruturada por meio da proposta de melhoria EIP-8365, agendada pelos desenvolvedores principais durante a reunião All Core Devs Consensus número 193, realizada em 10 de dezembro de 2026. A data exata de ativação na rede principal ainda não foi definida.

De acordo com a Fundação Ethereum, a alteração afeta apenas o processamento na camada de consenso. O contrato inteligente de depósito, situado na camada de execução da rede [Ethereum](/noticias/o-que-e-ethereum), continuará aceitando as transações tecnicamente. Contudo, a validação de consenso descartará a inclusão do validador. A equipe de desenvolvimento avaliou alternativas para devolver ou reter esses valores temporariamente, mas optou por manter o descarte definitivo do depósito sem reembolso.

## Prazo de migração e bloqueio na atualização Izar

Os operadores que já mantêm validadores com credenciais 0x00 ativas deverão migrar para o padrão 0x01 até a atualização seguinte, denominada Izar. Segundo a documentação oficial, a chegada de Izar causará a expulsão compulsória de todos os validadores restantes que ainda utilizem o formato 0x00.

Com essa saída forçada, o saldo em ether mantido por esses validadores ficará bloqueado sem possibilidade imediata de retirada. A fundação pontuou que eventuais mecanismos para recuperação dessa participação poderão ser desenvolvidos no futuro, mas ressaltou que não há garantias ou prazos para essa funcionalidade.

## Preparação para modelos pós-quânticos

O modelo 0x00 é o formato original implementado no lançamento da Beacon Chain em dezembro de 2020 e depende do esquema de assinaturas criptográficas BLS (Boneh-Lynn-Shacham). A conversão para o padrão 0x01 foi habilitada com a atualização Shapella, em abril de 2023. Desde então, o total de nós nesse formato caiu de aproximadamente 600 mil para 8.509 validadores ativos em 10 de dezembro de 2026, montante que reúne cerca de 317.300 ETH.

A transição definitiva é justificada pela preparação da infraestrutura contra computadores quânticos. Como a mudança do padrão 0x00 exige a validação por assinatura BLS, o formato precisa ser extinto antes que o protocolo adote esquemas pós-quânticos, cenário no qual assinaturas BLS poderiam perder a eficácia de segurança. Segundo a Fundação Ethereum, o aviso prévio busca assegurar que os operadores concluam a migração antes do início dos testes na rede Heze.
