# Como contribuir

## Branches e revisões

Comece cada tarefa a partir da `main` atualizada. Use `<frente>/<tarefa>` para identificar a branch. Em EDA, inclua seu nome para diferenciar análises paralelas.

```bash
git switch main
git pull --ff-only
git switch -c eda/ana-qualidade
```

Faça commits curtos e descritivos, como `docs: registra a fonte do dataset` ou `eda: analisa valores ausentes`. Envie sua branch, abra um pull request para a `main` e peça a revisão de outra pessoa do grupo. Para verificar estilo localmente, rode `python -m ruff check .` e `python -m ruff format --check .` com o ambiente do projeto. No PowerShell, use `./.venv/Scripts/python.exe` no lugar de `python` se o ambiente estiver desativado.

## Notebooks individuais

- Crie sua própria cópia do [notebook-base](notebooks/eda/template.ipynb) em `notebooks/eda/`. Use seu nome e tema, em minúsculas e separados por hífens.
- Leia a base acordada da [pasta de dados](data/) e use caminhos relativos à raiz do projeto. Se precisar compartilhar uma transformação reutilizável, alinhe a interface com quem cuida de `src/churn/`.
- Reinicie o kernel e execute todas as células antes da revisão. Limpe as saídas antes de salvar para o commit. Registre os gráficos e números usados como evidência conforme a necessidade da análise, sem expor registros individuais.
- Depois que os PRs individuais forem revisados, uma pessoa pode juntar as conclusões na [síntese da EDA](docs/eda-consolidada.md) em um PR próprio. O grupo revisa a síntese e combina o que entra no pipeline.
