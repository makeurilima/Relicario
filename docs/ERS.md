# Relicário: Especificação de Requisitos de Software

Makeuri de Lima Louzeiro · versão 1.1, 23/12/2026

## 1. Introdução

O Relicário é uma biblioteca pessoal de histórias lidas e assistidas. Além de organizar títulos e progresso, guarda o que cada obra fez sentir e por que despertou interesse.

Este documento orienta o planejamento, o desenvolvimento e a validação do sistema.

Destina-se à desenvolvedora, a quem administrar o catálogo e a quem ajudar a validar o produto.

## 2. Visão geral

### 2.1. Problema e objetivo

As listas hoje ficam em uma conversa do WhatsApp, e atualizar uma obra exige muitos passos. O objetivo é registrar e encontrar histórias pelo celular, com rapidez e sem perder informações.

### 2.2. O que diferencia o Relicário

- Sentimento em primeiro lugar: o que a obra fez sentir importa mais que o capítulo, e ajuda a decidir se vale reler ou rever.
- Memória do interesse: nas obras “Na mira”, o registro de por que ela quis ver ou ler.
- Escolha por emoção: filtros para decidir o que ler ou assistir agora (“É agora?”).
- Poucos passos: nenhuma tela ou botão sem necessidade.
- Registro por texto ou áudio, com mini assistente de IA que corrige, resume e preserva o original.
- Retrospectiva do ano.
- Estante imersiva: lombadas que se inclinam e mostram o título, com animação que pode ser ligada ou desligada.

### 2.3. Fases

- MVP: uso só da autora, no celular, com manhwas, doramas e séries BL. Detalhado no documento do MVP.
- Fases futuras: IA, áudio, APIs externas, outras categorias, escolha por emoção, retrospectiva, estante animada, temas por categoria, importação do WhatsApp, outros usuários e administração do catálogo.

Os requisitos abaixo descrevem o produto completo.

### 2.4. Fora do escopo

- Avisos e notificações de qualquer tipo.
- Envio de capas por usuários comuns no produto com catálogo oficial.
- Edição do catálogo oficial por usuários comuns.
- Diagramas como entregáveis obrigatórios.

## 3. Atores

- Usuário: pesquisa, adiciona, acompanha, avalia, registra sentimentos, cria obras provisórias e exclui os próprios registros.
- Administrador: cadastra e edita obras oficiais, completa capas, analisa solicitações e aprova ou vincula obras provisórias.
- APIs externas: serviços que fornecem títulos, capas, gêneros, lançamentos, temporadas e outros dados.

## 4. Status

São dois campos independentes.

### 4.1. Status da obra (situação da publicação)

- Em lançamento
- Em hiato
- Finalizada

[CONFIRMAR] se esta lista está completa.

### 4.2. Meu status (andamento do meu progresso)

- Na mira: quero ver ou ler.
- Em andamento: estou lendo ou assistindo.
- Pausado: eu interrompi e pretendo voltar.
- Concluído: terminei.
- Abandonado: não pretendo continuar.

[CONFIRMAR] se haverá também “Em dia” (alcancei o último capítulo ou episódio lançado).

## 5. Dados

### 5.1. Obra

- Título principal e títulos alternativos.
- Capa é obrigatória.
- Categoria, que define se o consumo é leitura ou série.
- País de origem.
- Gênero principal e gênero secundário opcional. Etiquetas livres em fase futura.
- Status da obra.
- Temporadas ou volumes, com número, nome opcional e total de episódios ou capítulos.
- Total de capítulos ou episódios, opcional.
- Descrição, informações de lançamento e referências externas (fases futuras).

### 5.2. Meu registro da obra

- Meu status.
- Progresso: temporada ou volume atual e número do último capítulo ou episódio.
- Nota de 0 a 10, com uma casa decimal.
- Sentimento: como me senti ou por que quero ver.
- Idioma em que li ou assisti. Por obra
- Data de inclusão e data de conclusão.

Há uma só nota e um só sentimento por obra, sem histórico. Essa decisão pode ser revista quando houver vários usuários.

### 5.3. Outras entidades

- Usuário: conta Google e preferências pessoais.
- Categoria e gênero: estruturas independentes. BL é gênero, não categoria.
- Obra provisória: criada por um usuário e ainda fora do catálogo oficial.
- Solicitação de inclusão: obra, solicitante, datas, situação e obra oficial vinculada.
- Fonte externa: nome, categoria atendida, identificador externo e origem dos dados.
- Lixeira: registro excluído, data da exclusão e data de remoção definitiva.

## 6. Requisitos funcionais

| Código | Requisito |
| --- | --- |
| RF01 | Criar a conta com login do Google. |
| RF02 | Manter o acesso aberto no aparelho, sem pedir login a cada uso. |
| RF03 | Separar o catálogo geral dos registros pessoais. |
| RF04 | Buscar e filtrar por qualquer informação, com destaque para categoria, gênero e os dois status. |
| RF05 | Consultar fontes externas conforme a categoria e mostrar os dados antes da importação. |
| RF06 | Permitir escolher e editar os dados importados. A edição do usuário vale só para a biblioteca dele. |
| RF07 | Adicionar obra à biblioteca sem duplicar os dados gerais. |
| RF08 | Cadastrar obra provisória quando ela não for encontrada, já utilizável na biblioteca. |
| RF09 | Gerar solicitação de inclusão para cada obra provisória. |
| RF10 | Restringir o cadastro e a edição de obras oficiais ao administrador, em área separada. |
| RF11 | Aprovar a obra provisória como oficial ou vinculá-la a uma obra já existente, preservando os dados pessoais. |
| RF12 | Obter capas de fontes externas ou pelo administrador. |
| RF13 | Classificar por categoria e permitir novas categorias. |
| RF14 | Registrar gênero principal e secundário. |
| RF15 | Registrar separadamente o status da obra e o meu status. |
| RF16 | Atualizar o progresso digitando o número do capítulo ou episódio. |
| RF17 | Registrar e alterar o idioma de acompanhamento. |
| RF18 | Avaliar de 0 a 10, com uma casa decimal. |
| RF19 | Registrar e editar o sentimento em texto livre. |
| RF20 | Ao concluir, pedir nota e sentimento, com a opção “depois”. O pedido pode ser desativado. |
| RF21 | Mover registros excluídos para a lixeira por 15 dias, com restauração. |
| RF22 | Fazer cópia de segurança automática dos registros e permitir restaurá-los. |

### 6.1. Requisitos de fases futuras

| Código | Requisito |
| --- | --- |
| RF23 | Registrar o sentimento por áudio. |
| RF24 | Corrigir e resumir o texto com o mini assistente de IA, guardando o original. |
| RF25 | Registrar com o assistente o que chamou atenção em uma obra “Na mira”. |
| RF26 | Sugerir o que ler ou assistir por filtros e emoção. |
| RF27 | Gerar a retrospectiva do ano. |
| RF28 | Exibir a estante com animação que o usuário liga ou desliga. |
| RF29 | Importar as listas do WhatsApp. |

## 7. Requisitos não funcionais

- RNF01, integridade: não perder nenhum registro. É a prioridade máxima.
- RNF02, usabilidade: ser fácil desde o primeiro uso; atualizar uma obra em até 3 toques, fora a digitação (meta).
- RNF03, desempenho: ser rápido. Metas de tempo ainda a definir.
- RNF04, salvamento: salvar cada alteração na hora, sem botão “salvar”.
- RNF05, segurança: cada pessoa vê apenas os próprios dados; a administração tem acesso restrito.
- RNF06, manutenção: permitir novas categorias, gêneros e APIs sem refazer o sistema.
- RNF07, fontes externas: respeitar termos de uso, limites, atribuição e direitos das imagens.

## 8. Regras de negócio

- RN01: uma obra pode estar no catálogo sem estar em nenhuma biblioteca.
- RN02: cada usuário tem registros independentes.
- RN03: só o administrador edita obras oficiais.
- RN04: aprovar ou vincular uma obra provisória não pode apagar progresso, nota, sentimento ou status.
- RN05: categorias e gêneros são independentes.
- RN06: nota e sentimento podem ficar para depois; não são exigidos no cadastro.
- RN07: nenhuma informação é apagada de imediato; a exclusão definitiva ocorre após 15 dias na lixeira.
- RN08: o sistema não envia avisos nem notificações.
- RN09: não há login repetido.

## 9. Integração com fontes externas (fase futura)

1. O sistema consulta o catálogo interno.
2. Consulta as APIs adequadas à categoria.
3. A pessoa escolhe o resultado e os dados a importar.
4. Confirma, e o registro pessoal é criado.

Sem resultado, a obra pode ser cadastrada como provisória. A integração deve tratar falhas, limites, dados ausentes, títulos alternativos e duplicidades.

## 10. Interface e identidade visual

- Elegante e criativa, sem tons nude, sem ser insossa nem brega.
- Verde musgo e floresta, clima de conto de fadas, chuva e outono.
- Fundo contínuo em degradê, seções pouco marcadas e paleta harmônica.
- Uma identidade única, com imersão por categoria: livros em sala aconchegante com lamparina e lareira; animes com sol e estética japonesa; doramas com ipês, romance, bicicleta, rios e lagos.
- Busca e botão de adicionar já na tela inicial.

## 11. Tecnologia

TypeScript, Next.js, Tailwind CSS, Supabase (banco, login e imagens), Vercel e PWA (site que pode ser instalado no celular como um app).

## 12. Aceitação e testes

O sistema será aceito quando as funções da fase entregue funcionarem e os testes confirmarem:

- cadastro, busca, atualização, conclusão e edição de obras;
- independência entre o status da obra e o meu status;
- permanência dos dados após fechar o app;
- restauração pela lixeira e pela cópia de segurança;
- isolamento dos dados entre contas e bloqueio da área administrativa;
- preservação dos registros ao aprovar ou vincular obras provisórias;
- tratamento de falhas das APIs.

## 13. Decisões pendentes

| Área | O que falta decidir |
| --- | --- |
| Capa | Obrigatória no cadastro (como no MVP) ou opcional quando não houver imagem. |
| Status | Lista final do status da obra e inclusão de “Em dia”. |
| Idioma | Por obra ou por temporada. |
| Sentimento | Se o “por que quis ver” continua no mesmo campo ou ganha um campo próprio, para não ser substituído ao concluir. |
| Exportação | Se haverá download dos registros em arquivo, além da cópia automática. |
| Cadastro provisório | Campos obrigatórios. |
| Duplicidade | Como identificar obras repetidas. |
| Categorias e gêneros | Listas iniciais completas. |
| APIs | Fontes por categoria. |
| Importação | Campos que podem ser importados e editados. |
| Progresso | Regras para obras sem temporada ou capítulo convencional. |
| Interface | Telas e navegação. |

## 14. Controle de versão

| Versão | Descrição |
| --- | --- |
| 1.0 | Consolidação das Rodadas 1, 2 e 3. |
| 1.1 | Diferenciais, separação dos status, fases, login com Google, sem notificações, cópia de segurança, identidade visual, tecnologia e alinhamento com o MVP. |