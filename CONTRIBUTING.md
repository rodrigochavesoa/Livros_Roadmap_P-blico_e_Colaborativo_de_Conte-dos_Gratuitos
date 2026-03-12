# Contribuindo — Roadmap Público e Colaborativo de Conteúdos Gratuitos

Obrigado por querer contribuir! Este documento explica como enviar livros, artigos, notas ou sugestões para este repositório de forma segura e organizada.

## Princípios

- Priorize materiais gratuitos e oficiais (autores, universidades, repositórios com permissão explícita).
- Respeite direitos autorais: se o conteúdo não for livre para redistribuição, adicione apenas um link e um resumo.
- Mantenha contribuições pequenas e revisáveis (um assunto por PR quando possível).

## Antes de começar

- Leia o `README.md` para entender a estrutura do repositório: [README.md](README.md#L1).
- Verifique se o material tem licença compatível com compartilhamento. Se houver dúvida, adicione apenas o link.

## Estrutura de pastas (resumo)

- `books/` — livros (apenas quando a licença permitir; preferir link)
- `articles/` — artigos e tutoriais
- `docs/` — guias e material de referência
- `contribuicoes/` — sugestões em andamento

## Passo a passo para contribuir (para iniciantes)

1. Faça um fork deste repositório.
2. Clone seu fork localmente:

```bash
git clone https://github.com/SEU_USUARIO/SEU_FORK.git
cd SEU_FORK
```

3. Crie uma branch com nome descritivo:

```bash
git checkout -b feature/add-book-titulo
```

4. Adicione arquivos ou links seguindo a estrutura (`books/`, `articles/`, etc.).
   - Se adicionar um arquivo (ex.: PDF), inclua um `README.md` com: título, autor, fonte (link), licença e um resumo curto.
   - Se adicionar apenas um link, crie um arquivo `*.md` com as mesmas informações (título, autor, link, licença, resumo).

5. Faça commits pequenos e com mensagem clara:

```bash
git add caminho/para/arquivo
git commit -m "Add: livro 'Título' — fonte: Autor / link"
git push origin feature/add-book-titulo
```

6. Abra um Pull Request no repositório original explicando a contribuição.

## Checklist antes de abrir o PR

- [ ] Fonte citada (link oficial)
- [ ] Licença verificada (ou apenas link se não puder redistribuir)
- [ ] Resumo / justificativa do porquê o material é útil
- [ ] Arquivos organizados na pasta correta

## Convenções úteis

- Nome da branch: `feature/` ou `fix/` seguido de descrição curta (ex.: `feature/add-book-utf8`).
- Mensagens de commit: comece com um verbo e um escopo curto, ex.: `Add: livro 'Título' — fonte`.

## Template mínimo para Pull Request

Título: `Add: <tipo> — <título do material>`

Descrição (exemplo):

- **Tipo:** Livro / Artigo / Tutorial
- **Título:** Nome do material
- **Autor / Fonte:** Nome do autor — [link oficial](URL)
- **Licença:** CC-BY / Domínio Público / Link indicando restrição
- **Resumo:** 1–2 frases sobre o conteúdo e para qual fase do roadmap se aplica
- **Arquivos adicionados:** `books/fundamentos/nome-do-arquivo` ou `articles/...`

## Como reportar problemas ou sugerir melhorias

Abra uma issue com título claro e, se possível, um rascunho simples de como a contribuição deve ser organizada.

## Verificação de licenças e conteúdo sensível

- Se o material for protegido por copyright com redistribuição proibida, NÃO envie o arquivo. Coloque apenas um link e um resumo.
- Sempre inclua a fonte original e um indicador de licença (quando disponível).

## Comunicação e revisão

- Mantemos conversas públicas nas issues e PRs.
- Seja respeitoso e claro nas descrições — isso ajuda revisores a aprovar mais rápido.

## Próximos passos (opcional)

Se quiser, eu posso também:
- Gerar templates separados para `ISSUE_TEMPLATE.md` e `PULL_REQUEST_TEMPLATE.md`.
- Gerar um `CODE_OF_CONDUCT.md` para a comunidade.

---

Agradecemos sua contribuição — pequenas ações ajudam muito quem está começando!