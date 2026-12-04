---
title: "Ethereum remarca atualização Glamsterdam na testnet Hoodi para 15 de dezembro"
description: "Após adiamento para análise de contratos inteligentes, desenvolvedores do Ethereum definem a ativação da atualização Glamsterdam na testnet Hoodi em 15 de dezembro de 2026."
seoTitle: "Ethereum remarca Glamsterdam na testnet Hoodi para dezembro"
seoDescription: "Desenvolvedores do Ethereum agendam a atualização Glamsterdam na testnet Hoodi para 15 de dezembro após análise técnica da EIP-8037."
pubDate: 2026-12-04T05:17:15-03:00
author: redacao
category: ethereum
tags: ["ethereum", "glamsterdam", "testnet hoodi", "atualização ethereum", "desenvolvimento blockchain"]
type: noticia
image: "/images/noticias/ethereum-remarca-atualizacao-glamsterdam-na-testnet-hoodi-para-15-de-dezembro.webp"
imageAlt: "Imagem ilustrativa: Free computer server room image"
imageCredit: "Imagem (CC0), via Rawpixel"
imageSource: "https://www.rawpixel.com/image/5912401/image-public-domain-black-technology"
imageLicenseUrl: "https://creativecommons.org/publicdomain/zero/1.0/"
sources:
  - title: "Glamsterdam Hoodi Testnet Reschedule"
    url: "https://blog.ethereum.org/en/2026/12/01/glamsterdam-hoodi-reschedule"
    publisher: "Ethereum Foundation Blog"
    accessed: 2026-12-04
draft: false
generatedBy: "gemini:gemini-3.7-flash"
reviewed: true
---
A Fundação Ethereum remarcou a ativação da atualização de rede Glamsterdam na rede de testes (testnet) Hoodi para o dia 15 de dezembro de 2026, às 16h12:24 pelo Horário de Brasília (19h12:24 UTC). A transição ocorrerá na época 143.616 e no slot 4.595.712. A confirmação ocorre semanas após o hard fork ter sido implementado com sucesso em outra rede de testes, a Sepolia, conforme registrado na [ativação na testnet Sepolia](/noticias/ethereum-glamsterdam-testnet-sepolia).

## Motivo do adiamento e deliberação técnica

O lançamento na testnet Hoodi havia sido suspenso temporariamente para que a equipe técnica investigasse potenciais conflitos entre a Proposta de Melhoria do Ethereum 8037 (EIP-8037) e contratos inteligentes operantes na rede principal. De acordo com a Fundação Ethereum, após análises aprofundadas e consultas durante a reunião ACDC #192 (chamada técnica dos desenvolvedores do consenso), os responsáveis decidiram seguir com o cronograma original sem aplicar alterações adicionais ao protocolo.

Na mesma época de ativação na Hoodi, o limite de gás (capacidade máxima de processamento de transações por bloco) da rede de testes será expandido para 200 milhões. A data para a implementação das mudanças na rede principal do [Ethereum](/noticias/o-que-e-ethereum) ainda não foi estabelecida pelos desenvolvedores.

## Mudanças estruturais com ePBS e listas de acesso

A atualização Glamsterdam reúne aprimoramentos simultâneos na camada de execução (denominada Amsterdam) e na camada de consenso (chamada Gloas). O objetivo central do pacote é expandir a capacidade de processamento da camada principal (L1) da rede.

Entre as novidades, a EIP-7732 estabelece a separação entre proponente e construtor de blocos diretamente no protocolo (conhecida pela sigla ePBS, do inglês *enshrined Proposer-Builder Separation*). O mecanismo prevê que o próprio protocolo processe a remuneração devida ao proponente, reduzindo a dependência de plataformas intermediárias. Essa separação também divide as etapas de validação de consenso e de execução, concedendo mais tempo aos validadores e criando um comitê para atestar a pontualidade na entrega dos blocos.

Já a EIP-7928 estabelece listas de acesso em nível de bloco (BALs, na sigla em inglês), responsáveis por registrar endereços e posições de armazenamento consultados. Essa estrutura viabiliza leituras de disco e validações de transações de forma paralela pelos nós validadores.

## Ajustes em taxas e orientações a nós

O protocolo também reorganiza os cálculos de gás para refletir com mais precisão a demanda sobre a infraestrutura. Enquanto a EIP-8037 passa a medir e elevar de forma separada as taxas para criação de novos dados de estado, a EIP-8038 altera custos de acesso a dados já armazenados.

A Fundação Ethereum informou que operadores de nós devem atualizar os softwares das camadas de execução e consenso antes de 15 de dezembro, acompanhando as versões compatíveis publicadas nas tabelas de lançamentos dos clientes de rede.
