Bem-vindo à `limarka-template-tcc` wiki. Esse repositório é responsável por contém os arquivos do esqueleto (modelo) para iniciar a escrita de um trabalho acadêmico com o [limarka](https://github.com/abntex/limarka). Além disso, este projeto contém várias outras novidades que facilitam a escrita de um trabalho acadêmico.

<img width="512" height="512" alt="android-chrome-512x512" src="https://github.com/user-attachments/assets/0e11849d-0587-4f08-83d4-e94aabf9c58f" />



## Arquivo de configuração

Na raiz do projeto você vai encontrar um arquivo de configuração chamado `configuracao.yaml`. Você precisará fazer alterações no arquivo para corresponder às suas especificações.

Veja o exemplo

```yaml
instituicao: Universidade/Faculdade do Brasil
author: Nome do autor
title: Título do trabalho
local: Cidade - UF
date: '2019'
titulacao: Minha-titulação
curso: Meu-curso
programa: Programa de Pós-Graduação em XXX
area_de_concentracao: Computação
```

**Atenção**: Na parte de configurações de textos é possível fazer a importação do conteúdo de um arquivo `markdown`. 
Essa configuração está disponível apenas para aqueles que estão usando esse modelo. Uma vez que, esta é uma das novidades que foram implementadas.

Veja o exemplo:

```yaml
resumo: '@import(pages/resumo.md)'
```

Ao usar o `@import` ele vai pegar o conteúdo do arquivo passado pelo parâmetro. Se você quiser também é possível digitar o texto manualmente.

```yaml
resumo: 'Texto para exemplo ao digitar o texto manualmente'
```

Se você não for utilizar o recurso, deixe ele com um texto vazio.

### Configuração para o Limarka Render HTML

- **published_time**: Digite o horário da publicação do seu artigo.
- **instituicao_website**: Link para o site, se não for utilizado deixe um texto com `#`
- **social_networks**: Informações das suas redes sociais

Veja o exemplo:

```yaml
social_networks:
  facebook: reinan_luiz
  instagram: reinan
  twitter: reinan
  github: reinanhs
```

- **pages_render**: Quais os arquivos `md` que serão exibidos na página inicial. Atenção os arquivos devem ficar na pasta `pages/`

## Importação de arquivos

No arquivo `trabalho-academico.md`, você pode usar a tag `@import` para pegar o conteúdo de outro arquivo `markdown`.

Veja o exemplo:

```md
## Motivação

@import('pages/motivacao.md')

## Objetivos

### Objetivo geral

```