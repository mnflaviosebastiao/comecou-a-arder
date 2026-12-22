# Começou a arder?

Página de vendas do guia prático da crise urinária. É um único arquivo, `index.html`, sem instalação.

## Antes de publicar

Preencha o bloco `CONFIG`, no começo do `index.html`:

| Campo | O que é |
|---|---|
| `checkout` | Link do checkout da Payt. Vazio, o botão mostra "Vendas em breve" |
| `preco` | Preço à vista |
| `parcelas`, `parcela`, `totalParcelado` | Parcelamento mostrado na oferta. Se mudar o preço na Payt, atualize aqui |
| `revisor` | Nome, profissão e registro de quem revisou o conteúdo. Vazio, o bloco fica escondido |
| `revisorFoto` | Link da foto (opcional) |
| `contato` | E-mail de suporte |

Os parâmetros da URL (UTMs) são repassados para o checkout.

O e-book e o cartão de emergência não ficam aqui: são entregues pela plataforma de vendas.
