## Data

11/03/2022 até 24/03/2022

## Objetivo da Sprint

Esta sprint teve como objetivo dar continuidade às contribuições no projeto e realizar as melhorias mapeadas em sprints anteriores. Esta sprint também teve como primeiro contato as revisões, por parte da comunidade Jandig, de PR's feitos anteriormente na disciplina, desta forma, a implementação das mudanças apontadas nas revisões também foi um objetivo.

## Participantes

| Nome | User no GitHub |
| -- | -- |
| Bruno Félix | [@Bruno-Felix](https://github.com/Bruno-Felix) |
| Danilo Domingo | [@Danilow200](https://github.com/Danilow200) |
| Edvan Gomes | [@Eddie-gomes](https://github.com/Eddie-gomes) |
| Gabrielle Ribeiro | [@Gabrielle-Ribeiro](https://github.com/Gabrielle-Ribeiro) |
| Gustavo Afonso | [@GustavoAPS](https://github.com/GustavoAPS) |
| Gustavo Duarte | [@gustavoduartemoreira](https://github.com/gustavoduartemoreira) |
| Hugo Sobral | [@KiSobral](https://github.com/KiSobral) |
| João Pedro José | [@sudjoao](https://github.com/sudjoao) |
| Lucas Lima | [@mibasFerraz](https://github.com/mibasFerraz) |
| Nicalo Ribeiro | [@nicaloribeiro](https://github.com/nicaloribeiro) |
| Sofia Patrocínio | [@sofiapatrocinio](https://github.com/sofiapatrocinio) |
| Victor Amaral | [@VictorAmaralC](https://github.com/VictorAmaralC) |

## Issues da Sprint

### Danilo, Gustavo Afonso e Gabrielle
| **Atividade** | **Descrição** |
| -- |  -- |
| **Issue** | [No login error message when there's a space in the field](https://github.com/memeLab/Jandig/issues/428) |
| **Pull Request** | [428 - No login error message when there's a space in the field](https://github.com/memeLab/Jandig/pull/448) |
| **O que foi feito** | O problema foi corrigido conforme especificado na issue. |
| **Problemas** | Apesar do problema ter sido resolvido conforme especificado na issue, essa solução não segue o padrão de outras partes do código, onde os espaços em branco são somente ignorados e nenhuma mensagem de erro é disparada. Além disso, no mesmo código em outros trechos encontramos algumas inconsistências, comentários de FIX-ME e códigos que são excelentes candidatos para refatoração.|
| **Solução** | Estamos discutindo com os mantenedores as possibilidades, pois podemos seguir o padrão do resto do código de ignorar os espaços em branco. Entretanto, esse comportamento de ignorar os espaços em branco não é o mais adequado para se lidar com a situação em que o usuário digita um espaço em branco no email/username no cadastro e no login. Se formos optar por lidar com a situação da forma mais adequada, isto é, disparando um erro quando houver um espaço em branco, todo o código deverá ser refatorado e para isso um nova issue deverá ser aberta.|

### Danilo, Gustavo Afonso e Gabrielle
| **Atividade** | **Descrição** |
| -- |  -- |
| **Issue** | [Change the sender name of the password recovery email to Jandig](https://github.com/memeLab/Jandig/issues/293) |
| **Pull Request** | [293 - Change the sender name of the password recovery email to Jandig](https://github.com/memeLab/Jandig/pull/452) |
| **O que foi feito** | O problema foi corrigido conforme especificado na issue. Utilizamos um email diferente do Jandig para testar se as modificações funcionam. |
| **Problemas** | Foi encontrado um problema no sistema de recuperação de email, onde no próprio site do Jandig, quando se tenta recuperar a senha, no momento em o email com a recuperação de senha deve ser enviado para o usuário, o código quebra. |
| **Solução** |Foi aberta uma issue [#450](https://github.com/memeLab/Jandig/issues/450) para reportar o problema de recuperação de email. Entretanto, essa issue só pode ser corrigida pelos mantenedores, já que o problema provavelmente está nas variáveis de ambiente no ambiente de deploy ou nas permissões para o acesso da SMTP ao servidor do email.|

### Gabrielle
| **Atividade** | **Descrição** |
| -- |  -- |
| **Issue** | [As a developer, I want to find easily an updated code of conduct, so I can read and understand it](https://github.com/memeLab/Jandig/issues/290) |
| **Pull Request** | [290 - As a developer, I want to find easily an updated code of conduct, so I can read and understand it](https://github.com/memeLab/Jandig/pull/449) |
| **O que foi feito** | O código de conduta foi atualizado para a versão 2.0. |
| **Problemas** | - |
| **Solução** | - |

### Gustavo Afonso, Gustavo Duarte, Gabrielle, Edvan e João Pedro Guedes
| **Atividade** | **Descrição** |
| -- |  -- |
| **Issue** | [Problem to Run Jandig ARte](https://github.com/memeLab/Jandig/issues/436) |
| **Pull Request** | [436 - Problem to Run Jandig ARte](https://github.com/memeLab/Jandig/pull/451) |
| **O que foi feito** | Foram mapeados os problemas que impediam o grupo de rodar o projeto e com isso os requirements foram atualizados. |
| **Problemas** | - |
| **Solução** | - |

### Sofia
| **Atividade** | **Descrição** |
| -- |  -- |
| **Issue** | [update translation .po](https://github.com/memeLab/Jandig/issues/241) |
| **Pull Request** | [241 - Update translation](https://github.com/memeLab/Jandig/pull/453) |
| **O que foi feito** | Ajuste na tradução de mensagens de erro em português |
| **Problemas** | - |
| **Solução** | Mudança na tradução de mensagens de erro |

### Hugo Sobral, João Pedro Guedes e Sofia
| **Atividade** | **Descrição** |
| -- |  -- |
| **Issue** | [As an user, I want to start writting a name of an exhibition and see it, so I don't need to find it in a long drop-down menu.](https://github.com/memeLab/Jandig/issues/261) |
| **Pull Request** | [261 - Improve dropdown menu exhibition](https://github.com/memeLab/Jandig/pull/454) |
| **O que foi feito** | Criação de um novo componente, através das classes do django, que possui o comportamento de listagem e pesquisa de exibições.. |
| **Problemas** | Dificuldade em entender como estava sendo criado o componente atual, dificuldade de documentação do django sobre a criação de elementos do tipo datalist. |
| **Solução** | Criação de uma classe que retorna um input com o datalist e uma classe que retorna um form com esse datalist |

### Gustavo Moreira, Nícalo e Victor
| **Atividade** | **Descrição** |
| -- |  -- |
| **Issue** | Revisar o PR 367 - Fix frontend error message for duplicated exhibit name and slugs #383 |
| **Pull Request** | [367 - Fix frontend error message for duplicated exhibit name and slugs](https://github.com/memeLab/Jandig/pull/456) |
| **O que foi feito** | Correção do texto presente nas mensagens para o usuário e tradução. Verificação de nomes duplicados e tradução dos textos presentes nas mensagens |
| **Problemas** | recuperação do código dos outros repositórios (da disciplina em semestres anteriores) e entendimento do código realizado pelos estudantes do semestre anterior para realização da alteração solicitada |
| **Solução** | Alteração dos textos e traduções solicitadas e correção das mensagens de erro para nome e slugs. E alteração da exhibit |

### Bruno e Lucas
| **Atividade** | **Descrição** |
| -- |  -- |
| **Issue** | Dívida técnica - [429 - undesired words and blank space](https://github.com/memeLab/Jandig/issues/429) |
| **Pull Request** | [REVIEW 429 - Undesired words and blank space](https://github.com/memeLab/Jandig/pull/447) |
| **O que foi feito** | Remoção das palavras indesejadas e remoção do espaço em branco |
| **Problemas** | O espaço em branco na verdade é um quadrado que não estava aparecendo |
| **Solução** | Remoção de duas classes div que estavam gerando as palavras indesejadas e o problema do blank space |

### Bruno, Lucas e Edvan
| **Atividade** | **Descrição** |
| -- |  -- |
| **Issue** | [289 - As an artist, I want to receive a warning when I try to upload the wrong file format, so I can publish the right one](https://github.com/memeLab/Jandig/issues/289) |
| **Pull Request** | -- |
| **O que foi feito** | -- |
| **Problemas** | O programa não avisa quando se tenta fazer upload de um tipo arquivo não aceito. |
| **Solução** | -- |

## Correção das mudanças apontadas nos PR's

### Hugo e Sofia
| **Pull Request** | **Descrição** | **Estado** |
| -- | -- | -- |
| [376 - Create profile page](https://github.com/memeLab/Jandig/pull/443) | Remoção de código inutilizado | Mergeado |

| **Pull Request** | **Descrição** | **Estado** |
| -- | -- | -- |
| [445 - Fix prospector errors](https://github.com/memeLab/Jandig/pull/446) | Solução de violações de código que passaram em branco e criação de documentação sobre o processo e a ferramenta | Mergeado |

## Versionamento
| **Data** | **Versão** | **Atividade** |**Responsável** |
| -- | -- | -- | -- |
| 23/03/2022 | 0.1 | Criação e Desenvolvimento da Wiki Sprint 4 | Gabrielle Ribeiro |
| 23/03/2022 | 0.2 | Adição de informações sobre a Issue 261 | João Pedro Guedes |
| 24/03/2022 | 0.3 | Adição do link do PR da Issue 261 e informações da Issue 241 | Sofia Patrocínio |
| 24/03/2022 | 0.4 | Adição do objetivo da sprint e da sessão de evoluções feitas em PR's anteriores | Hugo Sobral |
| 24/03/2022 | 0.5 | Adição de informações e link PR's 456 | Gustavo Duarte Moreira |