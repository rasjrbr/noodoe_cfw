# NewDoe em português brasileiro — guia independente

Este fork acompanha o [NewDoe original](https://github.com/SerialSniffyHeck3r/noodoe_cfw), projeto de Shin Seung Hyun / SerialSniffyHeck3r (Veritas Studio). Não é uma versão oficial da KYMCO nem uma redistribuição modificada do aplicativo. A documentação abaixo é uma introdução independente em PT-BR, sem alteração do firmware ou do código original.

**Estado de referência: 24 de dezembro de 2026.** Confira sempre as notas da versão original antes de tomar decisões sobre o painel.

## Qual projeto devo usar?

| Projeto | Finalidade | Situação |
|---|---|---|
| [OpenNoodoe](https://github.com/rasjrbr/OpenNoodoe) | Personalizar o sistema original usando Android | Código MIT; não substitui firmware |
| NewDoe | Explorar recursos de uma implementação alternativa no display original | Aplicativo e firmware distribuídos pelo autor; código-fonte privado |

Para começar, prefira OpenNoodoe. É possível validar a conexão e transferir uma fotografia com a moto estacionada sem substituir o software do painel. Isso também ajuda a identificar a revisão de hardware antes de qualquer projeto de laboratório.

## Recursos anunciados pelo NewDoe

O projeto descreve um aplicativo Android associado a firmware alternativo para o Noodoe, com mapas offline, indicação da posição, navegação por setas, personalização visual, informações de viagem e funções de mídia. O [manual do autor](https://github.com/SerialSniffyHeck3r/noodoe_cfw/blob/main/Projects/Manuals/Guide.en.md) é a referência para os detalhes de cada versão.

### Navegação: o que cada componente faz

- **GPS do telefone:** fornece posição e deslocamento.
- **Mapa offline:** representa as vias, usando dados de mapa compatíveis com Mapsforge.
- **Motor de rotas:** calcula o caminho no telefone; o manual atual cita BRouter.
- **Tela Noodoe:** apresenta os dados de navegação enviados pelo telefone.

Os dados de mapa e os dados de roteamento são conjuntos distintos. Sem ambos, determinadas funções podem ficar indisponíveis. A integração com Google Maps e OsmAnd é experimental, baseada nas informações de orientação disponibilizadas pelos aplicativos; não equivale a espelhar toda a tela do Google Maps.

## Compatibilidade e segurança

A versão [1.0.4.2](https://github.com/SerialSniffyHeck3r/noodoe_cfw/releases/tag/cfw-v1.0.4.2) identifica separadamente software em execução, programa de inicialização e pacote de recursos. A versão 5.16 do software original não comprova, sozinha, que um determinado painel aceita qualquer firmware alternativo.

O [relato de um AK 550 de 2017](https://github.com/SerialSniffyHeck3r/noodoe_cfw/issues/8) descreve uma incompatibilidade de armazenamento que interrompeu a instalação. Portanto, não recomendamos instalar o firmware alternativo em uma scooter operacional como primeiro teste. Alterações experimentais devem ser avaliadas em módulo sobressalente isolado por profissional qualificado, preservando indicadores obrigatórios e proteções de segurança. Não altere ABS, tração, imobilizador, hodômetro ou controles do motor.

## Atualização do projeto — 23 de dezembro de 2026

- **NewDoe Android 1.0.4.2 (build 183):** corrige a perda da preferência de idioma ao manter o mesmo pacote de idioma. A língua do aplicativo, a língua visível no painel e o pacote de firmware são três conceitos diferentes. Não foi anunciado suporte novo ao português brasileiro no painel.
- **Firmware 1.0.4.0:** os dois arquivos ZIP de firmware publicados têm o mesmo SHA-256 da versão 1.0.4.1, conforme os metadados de releases do GitHub. Não há firmware novo neste lançamento.
- **Evidência:** o autor relata testes com simuladores e telas Android, não em uma scooter. Um proprietário de AK 550 com SW de origem 5.16 relatou [reconexão bem-sucedida com o aplicativo 1.0.4.1 e CFW 1.0.4.0](https://github.com/SerialSniffyHeck3r/noodoe_cfw/issues/6#issuecomment-7994340076); isso não valida o novo APK, outras unidades nem o consumo em repouso. O risco de incompatibilidade permanece.
- **Recomendação:** manter o OpenNoodoe para o painel original; não iniciar alteração de firmware em veículo operacional a partir dessa novidade.

[Release original 1.0.4.2](https://github.com/SerialSniffyHeck3r/noodoe_cfw/releases/tag/cfw-v1.0.4.2) · [Commit original](https://github.com/SerialSniffyHeck3r/noodoe_cfw/commit/8a6898b4d15f7b8838a8e82a0fe92821570f395b)

### Independent English summary

NewDoe Android 1.0.4.2 (build 183) addresses a dashboard display-language preference reset when the language package stays the same. Dashboard firmware is still 1.0.4.0; GitHub's published SHA-256 digests for both firmware archives match those in 1.0.4.1. No new Brazilian Portuguese dashboard language is announced. The author reports simulated tests, not a physical scooter test for this APK. A separate AK 550 owner reported restored Bluetooth reconnection using the previous app and CFW 1.0.4.0; that limited report does not establish compatibility with every unit or battery behavior. Keep stock hardware testing reversible and isolate any firmware research on a spare module.

## Glossário dos nomes usados no aplicativo

| Inglês | Português |
|---|---|
| Device | Dispositivo |
| Home | Início |
| Custom | Personalização |
| Navigate | Navegação |
| Maps | Mapas |
| Turn-by-turn (TBT) | Orientação curva a curva |
| Firmware | Firmware |
| Bootloader | Programa de inicialização |
| Resources | Recursos |
| Stock | Original de fábrica |
| Diagnostics | Diagnóstico |
| Check current status | Verificar estado atual |
| Recovery | Recuperação |
| ODO | Hodômetro |

## Para contribuir

Este fork mantém a origem e a autoria do projeto. O repositório público original contém materiais de referência e lançamentos, mas o código do NewDoe está em repositório privado e não há licença pública identificada para o seu conteúdo. Uma tradução integral dos materiais e uma localização da interface dependem de autorização e, para o aplicativo, acesso ao código ou colaboração do desenvolvedor. Não se distribui APK alterado por engenharia reversa neste fork.

O próximo objetivo é colaborar com o autor para disponibilizar PT-BR na interface, revisar terminologia, documentar limitações regionais e preparar testes de bancada.

## Referências

- [Repositório original](https://github.com/SerialSniffyHeck3r/noodoe_cfw)
- [Notas de versões](https://github.com/SerialSniffyHeck3r/noodoe_cfw/releases)
- [Manual oficial do projeto](https://github.com/SerialSniffyHeck3r/noodoe_cfw/blob/main/Projects/Manuals/Guide.en.md)
- [OpenNoodoe original](https://github.com/SerialSniffyHeck3r/OpenNoodoe)
- [BRouter](https://brouter.de/brouter/)
