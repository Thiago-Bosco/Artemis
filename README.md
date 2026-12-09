# Artemis

Uma nova aba minimalista e personalizável para desenvolvedores. A identidade `{=>` combina uma chave de código com o arco e a flecha de Ártemis.

## Recursos

- Seis paletas: Graphite, Daylight, Ocean, Violet, Forest e Amber.
- Busca multimotor com Google, GitHub, npm, MDN, Stack Overflow, ChatGPT e YouTube.
- Comandos rápidos digitados diretamente na busca.
- Atalhos editáveis, ordenáveis e armazenados localmente.
- Relógio configurável em 12 ou 24 horas.
- Sites mais visitados usando a API `topSites` do navegador.
- Interface responsiva, navegação por teclado e suporte a movimento reduzido.

## Comandos de busca

Digite o prefixo seguido do termo:

| Prefixo | Busca |
| --- | --- |
| `g` | Google |
| `gh` | GitHub |
| `npm` | npm |
| `mdn` | MDN |
| `so` | Stack Overflow |
| `ai` | ChatGPT |
| `yt` | YouTube |

Exemplo: `gh artemis dashboard`.

Também é possível usar `/` para focar a busca e `Ctrl/Cmd + K` para abrir a central de comandos.

## Instalação local

1. Abra `chrome://extensions` no Chrome ou `edge://extensions` no Edge.
2. Ative o **Modo do desenvolvedor**.
3. Selecione **Carregar sem compactação**.
4. Escolha esta pasta do projeto.

Após alterações, use o botão **Recarregar** na página de extensões.

## Desenvolvimento

O projeto não possui dependências externas. Para executar os testes:

```bash
npm test
```

As preferências são salvas em `localStorage`. A única permissão solicitada pelo manifesto é `topSites`, usada exclusivamente para exibir os sites mais visitados na nova aba.

Consulte também a [política de privacidade](PRIVACY.md).

## Estrutura

```text
dashboard.html   Estrutura e diálogos
dashboard.css    Temas, responsividade e acessibilidade visual
dashboard.js     Estado, configurações e interface
search.js        Mecanismos, comandos e resolução de URLs
test/            Testes da busca
icons/           Ícones da extensão
```
