# Paulo Fernando — Desenvolvedor

Site pessoal bilíngue com apresentação, experiências, trajetória, estudos, interesses e contato.

## Páginas e idiomas

- Home: `index.htm` em português ou `index.htm?lang=en` em inglês.
- Conteúdo completo: `trajetoria.htm` em português ou `trajetoria.htm?lang=en` em inglês.

A home usa HTML, CSS e JavaScript, sem dependências ou etapa de build. A página de trajetória preserva o conteúdo original, usa Tailwind CSS e Google Fonts via CDN e suas traduções estão em `i18n.js`.

## Como rodar localmente

Abra `index.htm` no navegador ou inicie um servidor HTTP na raiz do projeto:

```bash
python3 -m http.server 8000
```

Acesse `http://localhost:8000/index.htm`. O site pode ser publicado em qualquer hospedagem estática; dependendo do serviço, configure `index.htm` como documento inicial.
