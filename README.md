# Relicário

Aplicação web que reúne, em um só lugar, as listas de acompanhamento de livros, séries, quadrinhos e outros conteúdos, com registro rápido de progresso e avaliação.

Status: em desenvolvimento (fase de planejamento do MVP).

## O problema

Manter listas em um aplicativo de mensagens consome tempo e não é prático. Para registrar que um único episódio foi assistido, é preciso:

- abrir a conversa e localizar a lista;
- procurar o título em meio ao texto;
- copiar, colar e editar o registro;
- enviar a nova versão e fixá-la novamente.

Quanto mais a lista cresce, mais difícil fica encontrar e atualizar cada item. Plataformas especializadas ajudam, mas costumam atender um tipo de conteúdo por vez, o que espalha as listas em vários lugares.

## O diferencial

- Tudo em uma única plataforma: diferentes tipos de conteúdo organizados no mesmo padrão.
- Poucos passos: meta de atualizar um item em até 3 toques, fora a digitação.
- Além do progresso: junto da nota, o registro do que cada obra fez sentir.

## MVP

A primeira versão valida a proposta com um único usuário, pelo celular, em três categorias: manhwas, doramas e séries.

- Login com Google, só na primeira vez.
- Cadastro e edição de obras em uma tela simples.
- Busca e filtros por categoria, gênero e status.
- Progresso por temporada ou volume e por episódio ou capítulo.
- Nota de 0 a 10 (com uma casa decimal), sentimento e idioma.
- Lixeira com recuperação por 15 dias.
- Cópia de segurança automática.

## Status

| Meu progresso | Publicação da obra |
| --- | --- |
| Na mira | Em lançamento |
| Em andamento | Em hiato |
| Pausado | Finalizada |
| Concluído | |
| Abandonado | |

## Ideias para o futuro

- Novas categorias, como livros, animes e mangás.
- Mini assistente de IA e registro por áudio.
- Escolha do que ler ou assistir pela emoção.
- Retrospectiva do ano e estante animada.
- APIs externas, catálogo oficial e outros usuários.

## Tecnologias planejadas

| Uso | Tecnologia |
| --- | --- |
| Linguagem | TypeScript |
| Aplicação web | Next.js e PWA |
| Estilo | Tailwind CSS |
| Banco, login e imagens | Supabase |
| Hospedagem | Vercel |
| Versionamento | Git e GitHub |

## Documentação

- [Especificação de requisitos](docs/ERS.md)
- [MVP](docs/MVP.md)

## Próximos passos

- Criar o projeto inicial.
- Modelar o banco de dados.
- Implementar o login.
- Cadastrar, listar e editar obras.

## Licença

Ainda não definida.

Projeto pessoal de Makeuri de Lima Louzeiro.
