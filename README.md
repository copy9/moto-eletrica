# Faísca Motos Elétricas

Site de demonstração de uma loja de scooters elétricas estilo citycoco (pneu largo), em português.

**Páginas** (navegação por âncora, tudo em `index.html`):

- `#inicio`: destaque com troca de cor do banco, modelos mais procurados, calculadora de economia, categorias pela Resolução Contran 996/2023 e passo a passo de compra
- `#catalogo`: 6 modelos com filtro por categoria e ordenação
- `#modelo-<id>`: ficha técnica, cores, preço no Pix e parcelamento, botão de WhatsApp
- `#sobre`: serviços e perguntas frequentes
- `#contato`: formulário que monta a mensagem para o WhatsApp

Nome da loja, preços, especificações, telefone e endereço são **exemplos** para trocar pelos dados reais. O número do WhatsApp fica na constante `WA` do script em `index.html`, e os modelos no array `M`.

## Como abrir

Abra `index.html` no navegador, ou publique a pasta em qualquer hospedagem estática (GitHub Pages, Netlify, Hostinger). Não precisa de build.

## Imagens

`img/*.jpg`: foto do produto ampliada 4× (super-resolução EDSR), com cinco cores de banco: conhaque, café, vermelho, areia e azul.
