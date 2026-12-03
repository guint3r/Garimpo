# ⛏️ garimpo

> Muito cascalho, algumas pepitas.

Projeto pra fuçar os HDs externos: descobrir o que tem em cada um, achar o que vale guardar e dar um destino pro resto.

## Objetivo

- **Mapear**: listar o conteúdo de cada HD (pastas, tipos de arquivo, tamanhos, datas).
- **Garimpar**: encontrar o que importa (fotos, documentos, projetos antigos).
- **Limpar**: identificar duplicados e lixo que só ocupa espaço.
- **Organizar**: decidir o que fica, o que vai pra backup e o que pode ser apagado.

## Estrutura

```
garimpo/
├── scripts/      # scripts de varredura e análise
└── relatorios/   # inventários e relatórios gerados de cada HD
```

## Regras do garimpo

- **Os arquivos dos HDs não entram neste repositório.** Aqui ficam só scripts e relatórios.
- Nada é apagado nos HDs sem revisão antes.
- O repositório é privado, porque os relatórios mostram nomes e caminhos de arquivos pessoais.
