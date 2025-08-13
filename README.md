# AAC UERJ — Site de Documentação (MkDocs + Material)

## Como rodar localmente
1. Instale as dependências (recomendado Python 3.10+):
   ```bash
   pip install mkdocs mkdocs-material pymdown-extensions
   ```

2. Suba o servidor de docs:
   ```bash
   mkdocs serve
   ```
   Acesse http://127.0.0.1:8000

3. Fazer o build estático (para deploy em GitHub Pages, S3, Vercel etc.):
   ```bash
   mkdocs build
   ```
   Os arquivos gerados ficam em `site/`.

## Dica
- O tema **Material** já inclui busca interna e atalhos. Pressione `/` para focar a busca.
- O arquivo `mkdocs.yml` define a navegação e as extensões ativas (Mermaid, admonitions, etc.).
