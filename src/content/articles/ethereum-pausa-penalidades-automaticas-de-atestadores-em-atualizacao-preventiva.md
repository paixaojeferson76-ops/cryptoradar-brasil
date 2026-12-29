---
title: "Ethereum pausa penalidades automáticas de atestadores em atualização preventiva para 2027"
description: "Ethereum Foundation agenda ativação da EIP-8560 para 7 de janeiro de 2027. Medida suspende penalidades de atestadores temporariamente como precaução antes da migração para criptografia pós-quântica."
seoTitle: "Ethereum pausa penalidades de atestadores em atualização"
seoDescription: "Atualização EIP-8560 na camada de consenso do Ethereum pausa penalidades de atestadores antes da transição pós-quântica."
pubDate: 2026-12-29T17:32:24-03:00
author: redacao
category: ethereum
tags: ["ethereum", "validadores", "criptografia", "consenso", "atualizacao"]
type: noticia
image: "/images/noticias/ethereum-pausa-penalidades-automaticas-de-atestadores-em-atualizacao-preventiva.webp"
imageAlt: "Imagem ilustrativa: Cryptocurrency transaction"
imageCredit: "Imagem por Mikael Häggström (CC0), via Wikimedia Commons"
imageSource: "https://commons.wikimedia.org/w/index.php?curid=66043104"
imageLicenseUrl: "https://creativecommons.org/publicdomain/zero/1.0/deed.en/"
sources:
  - title: "Consensus Layer upgrade for January 7, 2027: temporarily pausing automatic attester slashings"
    url: "https://blog.ethereum.org/en/2026/12/29/cl-upgrade-jan727"
    publisher: "Ethereum Foundation Blog"
    accessed: 2026-12-29
draft: false
generatedBy: "gemini:gemini-3.8-flash"
reviewed: true
---
Em 7 de janeiro de 2027, às 03h27 (horário de Brasília), a rede [Ethereum](/noticias/o-que-e-ethereum) passará por uma atualização em sua camada de consenso (*Consensus Layer*) para suspender temporariamente as penalidades automáticas aplicadas a validadores atestadores (*attester slashings*). Segundo a Ethereum Foundation, a alteração é implementada pela proposta EIP-8560 e passará a valer na época (*epoch*) 501248 da rede principal.

## Proteção preventiva contra riscos criptográficos

De acordo com a publicação oficial da fundação, a pausa foi decidida por desenvolvedores do núcleo da rede durante reuniões técnicas realizadas em dezembro. O objetivo da medida é mitigar riscos teóricos caso assinaturas agregadas BLS, utilizadas por validadores para atestar a validade de blocos, venham a ser fragilizadas por modelos futuros avançados de inteligência artificial.

Nas regras de consenso do protocolo, o *attester slashing* serve como penalidade econômica e prova de que validadores assinaram votos conflitantes. Segundo os desenvolvedores, uma assinatura forjada poderia resultar na punição simultânea de múltiplos validadores honestos. A desativação remove essa penalidade automatizada, mas mantém inalteradas as quantidades de participação (*stake*) exigidas para que as transações atinjam a finalidade na [blockchain](/noticias/o-que-e-blockchain).

## Requisitos de atualização para operadores de nós

A mudança ocorre por meio de uma bifurcação suave (*soft fork*). Para que a nova regra seja aplicada com segurança, operadores de validadores precisam atualizar tanto o nó de consenso (*beacon node*) quanto o cliente validador antes do prazo estipulado. Os clientes de execução não necessitam de modificações, exceto quando integrados a um cliente de consenso.

Os nós atualizados deixarão de aceitar e propagar penalidades automáticas de atestadores, e quaisquer blocos que as contenham serão rejeitados. Por outro lado, a fundação informou que penalidades para proponentes de blocos (*proposer slashings*) continuam ativas para quem propor blocos divergentes no mesmo intervalo de tempo (*slot*). Caso necessário, sanções ainda podem ser executadas manualmente pelos processos de governança da rede.

## Próximos passos e assinaturas pós-quânticas

Segundo o cronograma divulgado pela Ethereum Foundation, a previsão é que as penalidades automáticas de atestadores voltem a ser ativadas no primeiro trimestre de 2027, período em que as assinaturas dos validadores devem ser atualizadas para esquemas de criptografia pós-quântica.
