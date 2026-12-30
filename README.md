# Nexora AI

**Inteligência que conecta conhecimento.** Assistente local para suporte e treinamento que responde com base em documentos.

> **Status: em desenvolvimento.** Assistente local, ainda sem publicação pública.
>
> Este repositório é uma **vitrine**: tem a descrição e as imagens do projeto. O código é privado.
>
> **Privacidade:** roda localmente (Ollama) e responde com base nos documentos importados; contas e permissões são locais. Sem cookies de rastreamento nesta vitrine.
> As imagens usam conta e documentos fictícios.

## O problema

Procedimentos ficam espalhados em manuais, apresentações e transcrições. Quem atende perde tempo procurando, e respostas sem fonte geram retrabalho.

## O que a Nexora faz

- Importa TXT, MD, PDF, DOCX e PPTX em lote
- Faz busca textual (SQLite FTS5) e cita a fonte na resposta
- Avisa quando não há documentação, em vez de inventar um procedimento
- Usa contas locais com perfis e aplica as permissões antes da busca
- Gera guias passo a passo
- Roda o modelo de linguagem localmente, com Ollama

## Telas

### Início
![Tela inicial da Nexora AI](imagens/inicio.webp)

### Base de conhecimento
![Importação de documentos](imagens/base-de-conhecimento.webp)

### Sem fonte, sem invenção
![Resposta quando não há documentação](imagens/resposta-sem-fonte.webp)

### Acesso
![Criação da conta de administrador](imagens/login.webp)

## Tecnologias

| Camada | Tecnologia |
| --- | --- |
| Interface | Next.js |
| API | FastAPI (Python) |
| Dados e busca | SQLite com FTS5 |
| Modelo local | Ollama (qwen3:1.7b) |
| Qualidade | Testes automatizados e CI |

## Limites atuais

- A busca é textual, ainda sem embeddings
- É um projeto pessoal em evolução

## Autor

Allan de Melo Correa · [contatoallancorrea.com.br](https://www.contatoallancorrea.com.br)
