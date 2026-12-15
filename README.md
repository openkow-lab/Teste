# Repositório CidaPOL

Repositório de acesso aberto do **CidaPOL – Laboratório de Ciência da Política** (Universidade do Estado de Santa Catarina, UDESC). Reúne dados de pesquisa, textos, apresentações e normas produzidos por pesquisadoras e pesquisadores do laboratório, para consulta, citação e reutilização.

🔗 **Site:** https://openkow-lab.github.io/Teste/

---

## O que será arquivado

- **Bancos de dados de pesquisa** (ciência aberta): revisão de literatura e investigação empírica
- **Slides de defesa**
- **Teses, dissertações e TCCs** de pesquisadores do CidaPOL, com orientação da Profa. Dra. Samira Kauchakje
- **Textos publicados**: artigos, capítulos e livros
- **Sumários executivos**
- **Material de divulgação científica** para organizações públicas
- **Normas do laboratório**: coautoria, declaração de uso de IA, nota de participação CidaPOL, entre outras
- **Links de grupos associados** ao CidaPOL
- **Links de sites e dados de interesse**
- Outras coleções, a definir

---

## Estrutura do repositório

```
Teste/
├── index.html          # página inicial (lê data/pesquisas.json)
├── README.md           # este arquivo
├── assets/             # logos e imagens do site
├── data/
│   └── pesquisas.json  # catálogo do acervo
└── documentos/         # arquivos (PDFs etc.) referenciados no catálogo
```

O site é estático e publicado pelo **GitHub Pages**. Cada vez que um arquivo é alterado no ramo `main`, a página é atualizada em um a dois minutos.

---

## Como adicionar um item ao acervo

**1. Envie o arquivo** para a pasta `documentos/` (botão *Add file → Upload files*).

**2. Registre o item** em `data/pesquisas.json`, acrescentando um novo bloco à lista:

```json
{
  "id": 2,
  "titulo": "Título do trabalho",
  "autor": "Nome do autor",
  "tipo": "Artigo",
  "ano": 2026,
  "resumo": "Uma ou duas frases sobre o conteúdo.",
  "acesso": "publico",
  "link_arquivo": "documentos/nome_do_arquivo.pdf",
  "tags": ["artigo", "CIdaPOL"]
}
```

| Campo | Descrição |
|---|---|
| `id` | Número único, sem repetir |
| `titulo` | Título completo |
| `autor` | Autoria (separe vários nomes com ponto e vírgula) |
| `tipo` | Categoria usada no filtro do site (ex.: `Artigo`, `Tese`, `Slides`, `Banco de dados`). Mantenha a grafia padronizada |
| `ano` | Ano de publicação ou defesa |
| `resumo` | Texto curto exibido no cartão |
| `acesso` | `"publico"` mostra o botão *Abrir documento*; qualquer outro valor mostra *Acesso restrito* |
| `link_arquivo` | Caminho relativo, **sem barra no início** (`documentos/arquivo.pdf`) |
| `tags` | Palavras-chave; clicar em uma tag filtra o acervo |

### Cuidados

- Separe os blocos por **vírgula**, sem vírgula depois do último. Um JSON inválido impede o carregamento de todo o acervo.
- O GitHub Pages diferencia **maiúsculas de minúsculas**: `Artigo.pdf` e `artigo.pdf` são arquivos diferentes.
- Evite espaços e acentos nos nomes dos arquivos (use `qca_process_tracing.pdf`, não `QCA e Process Tracing.pdf`).

---

## Como citar

Ao usar materiais deste repositório, cite autoria, título, ano e endereço da página. A licença de cada item deve ser informada no próprio registro ou no documento.

> Modelo: SOBRENOME, Nome. *Título*. Ano. Disponível em: https://openkow-lab.github.io/Teste/. Acesso em: AAAA-MM-DD.

---

## Normas

As normas do laboratório (coautoria, declaração de uso de IA, nota de participação CidaPOL) ficam na pasta `normas/` e são listadas na página inicial.

---

## Licença

*A definir.* Sugestão para dados e textos de ciência aberta: [Creative Commons Atribuição 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.pt-br). Defina a licença com a coordenação do laboratório antes de publicar.

---

## Contato

*Incluir aqui o e-mail institucional do laboratório ou do responsável pelo repositório.*

---

<sub>Universidade do Estado de Santa Catarina (UDESC) · Laboratório de Ciência da Política (CidaPOL)</sub>
