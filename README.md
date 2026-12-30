# Meu Laboratório de Código — v2.0

Canivete suíço para desenvolvedores: edite e execute HTML e Python, gere componentes, QR Codes e códigos de barras, analise redes IPv4 e domínios — tudo localmente, no navegador.

## Como usar

Abra `index.html` no navegador ou sirva a pasta com qualquer servidor estático:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

A aplicação é 100% local (sem instalação), instalável como PWA e não exige backend. Algumas ferramentas carregam bibliotecas via CDN (Monaco, Pyodide, etc.) e recursos externos opcionais (DNS-over-HTTPS, Globalping).

## Ferramentas

- **Editor de Código** — HTML e Python com Monaco, execução, console, formatação e pré-visualização.
- **Geradores de Código** — mais de 40 geradores de elementos HTML prontos para usar e testar no editor.
- **Gerador de QR Code** — cores, tamanho, correção de erro, Wi-Fi, vCard, Base64 e PNG.
- **Imagens & Base64** — conversão local e manipulação de fotos (redimensionar, filtros, formatos).
- **Analisador de IP** — IPv4/CIDR: rede, broadcast, máscara, wildcard, classe, hosts e sub-rede.
- **Tabela de Sub-redes** — referência rápida IPv4: CIDR, máscara, total de IPs e endereços utilizáveis.
- **Conversor de Domínios** — partes da URL, parâmetros, punycode e consulta DNS.
- **Diagnóstico de Rede** — ping e traceroute distribuídos com sondas reais (Globalping).
- **Ferramentas Extras** — conversores, SEO, IA de texto, paleta de cores, e-mails, códigos de barras e mais.
- **Meus Projetos** — biblioteca local para salvar, pesquisar, renomear, duplicar, exportar e importar códigos.

Atalho `Ctrl + K` para pesquisar ferramentas.

## Estrutura

| Arquivo | Função |
| --- | --- |
| `index.html` | Aplicação completa (interface, estilos e lógica empacotados em um único arquivo) |
| `manifest.webmanifest` | Manifesto PWA |
| `sw.js` | Service worker com cache leve do shell offline-first |
| `icons/lab-icon.svg` | Ícone da aplicação |

Os dados (projetos, favoritos e configurações) ficam no `localStorage` do navegador.
