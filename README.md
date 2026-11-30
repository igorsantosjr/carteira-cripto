# Painel de investimentos

Painel pessoal de criptoativos, publicado via GitHub Pages e atualizado
automaticamente pelo GitHub Actions a cada ~20 minutos.

## Privacidade

- Os dados da carteira ficam somente em `data/estado.enc`, cifrado com
  AES-256-GCM (chave derivada por PBKDF2-SHA256, 600 mil iterações).
- O `index.html` publicado também é cifrado e só abre com a frase secreta,
  decifrado no próprio aparelho.
- Os logs do Actions não exibem valores: o script roda em modo silencioso.
- Nunca faça commit de arquivos de dados em claro (`data/carteira.json`).

## Editar a carteira

Use a página `editar.html`: ela decifra, edita e cifra de novo no próprio
navegador. Depois, cole o resultado em `data/estado.enc` e faça o commit.

## Atualizar à mão

Aba **Actions** → *Atualizar painel de investimentos* → **Run workflow**.
