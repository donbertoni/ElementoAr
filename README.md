# Elemento Ar

Site do curso **Yoga Aéreo: Uma Introdução ao Voo**, com Fernanda Lagni (Elemento Ar, Florianópolis/SC).

Página estática única (`index.html`, Tailwind via CDN), pronta para GitHub Pages.

## Configuração

No final do `index.html`, edite o objeto `CONFIG`:

- `whatsapp`: número com DDI e DDD, só dígitos (ex.: `5548999999999`).
- `plans.*.checkoutUrl`: links de pagamento do Mercado Pago de cada plano.

## Imagens

Envie para a raiz do repositório (enquanto não existirem, o site mostra um placeholder):

- `FernandaLagni.png` (foto da instrutora)
- `elemantoar1.png`, `elemantoar2.png` (instrutora em prática)
- `elemantoar3.png` (alunas em prática)

## Rodar localmente

```bash
python3 -m http.server 8000
```

Abra http://localhost:8000.
