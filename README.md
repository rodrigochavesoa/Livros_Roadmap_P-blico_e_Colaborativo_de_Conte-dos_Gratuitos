# Roadmap Público e Colaborativo de Conteúdos Gratuitos

Projeto comunitário para reunir, organizar e facilitar o acesso a livros, documentos e artigos gratuitos sobre fundamentos da programação e temas relacionados.

**Sobre:**
- **Objetivo:** Criar um repositório curado de recursos gratuitos (livros, artigos e documentos) voltado para iniciantes e para quem deseja reforçar fundamentos.
- **Foco:** Conteúdos gratuitos, base conceitual e materiais que não perdem valor com o tempo (fundamentos, sistemas, arquitetura, Linux, etc.).

**Por que este repositório:**
- Centralizar materiais de qualidade para reduzir ruído e ansiedade de quem começa.
- Permitir contribuição aberta da comunidade para manter o roadmap atualizado.

**Conteúdo esperado**
- Livros (PDF, EPUB ou links para versões oficiais gratuitas)
- Artigos e tutoriais curados
- Notas e resumos organizados por tema/fase do aprendizado

**Público-alvo:**
- Iniciantes em programação
- Estudantes buscando organizar estudos sobre fundamentos
- Qualquer pessoa interessada em materiais gratuitos e bem documentados

**Como começar (local)**
1. Clone o repositório:

```bash
git clone https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git
cd SEU_REPOSITORIO
```

2. Explore o roadmap inicial em [PROMPT.md](PROMPT.md#L1).

**Estrutura sugerida do repositório**

- `books/` — coleções de livros e arquivos, organizados por assunto
- `articles/` — artigos selecionados e resumos
- `docs/` — materiais de referência e guias (ex.: `docs/Linux/`)
- `contribuicoes/` — submissões em andamento e sugestões da comunidade
- `README.md` — este arquivo


Exemplo de organização para um livro:

```
books/
	└── fundamentos-programacao/
			├── README.md        # resumo do livro e link/atribuições
			├── livro.pdf        # somente se licença permitir
			└── notas.md
```

**Como contribuir (passo a passo para iniciantes)**

1. Fork este repositório.
2. Crie uma branch com um nome claro: `feature/add-book-nome`.
3. Adicione seu arquivo ou link em `books/` ou `articles/` e atualize/adicione um `README.md` explicando a fonte e a licença.
4. Faça commits pequenos e descritivos:

```bash
git add caminho/para/arquivo
git commit -m "Add: livro 'Título' — fonte: autor / link"
git push origin feature/add-book-nome
```

5. Abra um Pull Request descrevendo a contribuição e a fonte do material.

Dicas rápidas:
- Sempre cite a fonte e verifique a licença do material antes de adicionar arquivos binários.
- Prefira links oficiais (autores, universidades, editoras que oferecem versões gratuitas).
- Se o material tem restrição de copyright, adicione apenas um link e um resumo, não o arquivo.

**Boas práticas para commits e PRs**
- Mensagens de commit curtas e objetivas.
- Explique no PR por que o material é útil e em qual estágio do roadmap ele se encaixa.

**Licença**
Este repositório reúne links e materiais de terceiros. Sempre respeite as licenças originais dos conteúdos. Recomenda-se incluir, quando possível, apenas materiais com licença compatível com compartilhamento (ex.: domínio público, Creative Commons apropriado) ou links para as fontes oficiais.

**Contato / Suporte**
Abra uma issue para discutir sugestões de estrutura, inclusão de materiais ou dúvidas.

---
