# Relatório de Teste Exploratório - Site Bolt (bolt.com.br)

**Autor:** Larissa Santana
**Data:** 20 de Janeiro de 2026
**Escopo:** Área Institucional e Teste Exploratório Geral

## 1. Introdução

Este relatório detalha os resultados de um teste exploratório realizado no website da Bolt (https://bolt.com.br/), com foco principal na área **Institucional** localizada no rodapé da página. O objetivo foi identificar e documentar bugs, além de propor melhorias para a experiência do usuário, conforme solicitado.


## 2. Escopo do Teste

O foco principal do teste foi a seção **Institucional** do rodapé, que, segundo a solicitação, tem a função de **informar e instruir clientes e colaboradores**.

Os itens testados e seus comportamentos esperados eram:

| Item do Menu | Comportamento Esperado |
| :--- | :--- |
| Sobre a Bolt | Redirecionar para informativo da “BoltCard” |
| Grupo Adriano Cobuccio | Redirecionar para página do “Grupo Adriano Cobuccio” |
| Atendimento online | Iniciar atendimento com suporte “Bolt” |
| Ouvidoria | Redirecionar para guia “Fale conosco” |
| Contato | Semelhante a Ouvidoria |
| Política de Segurança Cibernética | Redirecionar para a página da política e fornecer acesso ao PDF |
| Política e Normas Internas de PLD | Redirecionar para a página da política e fornecer acesso ao PDF |

## 3. Bugs Encontrados na Área Institucional

Foram identificados **cinco (5)** bugs críticos e de alto impacto na usabilidade e conformidade legal na área Institucional.

| Item | Tipo de Bug | Descrição | Gravidade |
| :--- | :--- | :--- | :--- |
| **Política de Segurança Cibernética** | Link Quebrado (404 Not Found) | O link não leva a nenhuma página, resultando em um erro 404. | Crítica |
| **Política e Normas Internas de PLD** | Link Quebrado (404 Not Found) | O link não leva a nenhuma página, resultando em um erro 404. | Crítica |
| **Ouvidoria** | Redirecionamento Incorreto | O link redireciona para o topo da página inicial, e não para a guia "Fale conosco". | Alta |
| **Contato** | Redirecionamento Incorreto | O link redireciona para o topo da página inicial, e não para a guia "Fale conosco". | Alta |
| **Grupo Adriano Cobuccio** | Acesso Bloqueado | O link redireciona para o site do Grupo, mas o acesso é bloqueado por um desafio de segurança (Cloudflare). | Média |

### Detalhamento dos Bugs

#### Bugs Críticos (Links Quebrados)

Os links para as políticas de segurança e PLD estão inoperantes. A ausência de acesso a documentos de **Política de Segurança Cibernética** e **Política e Normas Internas de PLD** representa um risco de conformidade e falha grave na função de **informar e instruir clientes e colaboradores** sobre temas sensíveis e obrigatórios.

#### Bugs de Redirecionamento Incorreto

Os links de **Ouvidoria** e **Contato** não cumprem o comportamento esperado. Em vez de direcionar para páginas específicas ou seções relevantes eles apenas recarregam a página inicial e redireciona para o topo.

#### Bug de Acesso Bloqueado

O link **Grupo Adriano Cobuccio** redireciona para o domínio correto (`https://grupoadrianocobuccio.com.br/`), mas o acesso é bloqueado. Embora o link de destino esteja correto, o resultado final para o usuário é a impossibilidade de acessar a informação.

## 4. Casos de Teste em Gherkin

Os bugs identificados foram documentados em formato Gherkin para facilitar a comunicação entre as equipes de desenvolvimento e QA.


Funcionalidade: Links da Área Institucional
  Como um usuário do site Bolt
  Eu quero que os links da área Institucional funcionem corretamente
  Para que eu possa acessar informações importantes sobre a empresa


  Cenário: Acesso bloqueado ao link "Grupo Adriano Cobuccio"

    Dado que eu estou na página inicial da Bolt
    Quando eu clico no link "Grupo Adriano Cobuccio" na seção Institucional
    Então eu deveria ser redirecionado para a página do "Grupo Adriano Cobuccio"
    Mas o acesso é bloqueado por uma tela de segurança (Cloudflare)

  Cenário: Redirecionamento incorreto do link "Ouvidoria"

    Dado que eu estou na página inicial da Bolt
    Quando eu clico no link "Ouvidoria" na seção Institucional
    Então eu deveria ser redirecionado para a guia "Fale conosco"
    Mas eu sou redirecionado para o topo da página inicial

  Cenário: Redirecionamento incorreto do link "Contato"

    Dado que eu estou na página inicial da Bolt
    Quando eu clico no link "Contato" na seção Institucional
    Então eu deveria ser redirecionado para a guia "Fale conosco" (semelhante a Ouvidoria)
    Mas eu sou redirecionado para o topo da página inicial

  Cenário: Link quebrado para "Política de Segurança Cibernética"

    Dado que eu estou na página inicial da Bolt
    Quando eu clico no link "Política de Segurança Cibernética" na seção Institucional
    Então eu deveria ser redirecionado para a página da política e ter acesso ao PDF
    Mas eu recebo um erro "404 Not Found"

  Cenário: Link quebrado para "Política e Normas Internas de PLD"

    Dado que eu estou na página inicial da Bolt
    Quando eu clico no link "Política e Normas Internas de PLD" na seção Institucional
    Então eu deveria ser redirecionado para a página da política e ter acesso ao PDF
    Mas eu recebo um erro "404 Not Found"


## 5. Testes Exploratórios Gerais (Bônus)

Além da área Institucional, foi realizada uma breve exploração em outras áreas da página, focando em usabilidade e funcionalidade.

| Área | Observação | Status |
| :--- | :--- | :--- |
| **Atendimento Online** | O link redireciona corretamente para um chat bot (`https://chat-brasilcard.grupoadrianocobuccio.com.br:9120/...`). | OK |
| **Navegação Principal** | Os links do menu superior (`Início`, `Sobre a Bolt`, `ATENDIMENTO ONLINE`, `ÁREA DO LOJISTA`, `ADQUIRA SUA BOLT`) funcionam corretamente. | OK |
| **Responsividade** | A página parece ser responsiva, adaptando-se bem ao formato de visualização. | OK |
| **Conteúdo Principal** | O conteúdo sobre a Mini Bolt e os benefícios está claro e bem estruturado. | OK |
| **Links do Portal do Lojista** | Os links do Portal do Lojista (e.g., `Solicitação de antecipação`, `Fale conosco`) redirecionam para o chat bot ou para o topo da página, indicando que a maioria são âncoras ou links para o chat. O link `Fale conosco` no Portal do Lojista também leva ao chat bot, o que é um comportamento aceitável. | OK (Com ressalvas) |

## 6. Melhorias Sugeridas (Bônus)

Com base na análise exploratória, as seguintes melhorias são sugeridas para otimizar a experiência do usuário e a manutenção do site:

### A. Correção de Bugs e Manutenção de Links

1.  **Prioridade Máxima:** Corrigir imediatamente os links quebrados (404) das políticas de **Segurança Cibernética** e **PLD**.
2.  **Usabilidade:** Implementar redirecionamentos corretos para os links  **Ouvidoria** e **Contato**, garantindo que o usuário seja levado ao conteúdo prometido.
3.  **Acessibilidade:** Investigar o bloqueio do Cloudflare no link **Grupo Adriano Cobuccio**. 

### B. Melhorias de Usabilidade e Conteúdo

1.  **Consistência de Navegação:** Se os links **Ouvidoria** e **Contato** devem ser semelhantes a uma guia "Fale Conosco", é recomendado que eles redirecionem diretamente para o mesmo destino do link **Atendimento Online** (o chat bot), ou para uma página dedicada com todos os canais de contato.

2.  **Informações de Contato no Rodapé:** As informações de contato (`contato@boltcard.com.br / 35 3573-2777`) no rodapé estão em texto simples. Sugere-se transformá-las em links clicáveis (e.g., `mailto:` para o e-mail e `tel:` para o telefone) para facilitar o contato em dispositivos móveis.

## 7. Conclusão

O teste exploratório identificou uma série de falhas na área Institucional, com destaque para os **links quebrados (404)** das políticas de segurança e PLD, que são de **gravidade crítica**. A correção desses bugs deve ser a prioridade imediata para garantir a conformidade e a credibilidade do site.

