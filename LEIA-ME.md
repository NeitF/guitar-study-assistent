# Notas no braço

App web instalável (PWA) para decorar as notas das cordas 4, 5 e 6 da guitarra.

## Como colocar no celular

O navegador só libera o microfone em sites **https**, então a pasta precisa ser hospedada.
O jeito mais simples e gratuito é o GitHub Pages:

1. Crie uma conta em https://github.com (se ainda não tiver).
2. Crie um repositório novo e público, por exemplo `notas-no-braco`.
3. Na página do repositório, clique em **Add file → Upload files** e arraste todos os arquivos
   desta pasta (`index.html`, `sw.js`, `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`). Clique em **Commit changes**.
4. Vá em **Settings → Pages**, em *Branch* escolha `main` e `/ (root)` e salve.
5. Depois de 1 ou 2 minutos o app fica em `https://SEU-USUARIO.github.io/notas-no-braco/`.

No celular, abra esse endereço e instale:

- **Android (Chrome):** menu ⋮ → *Adicionar à tela inicial* / *Instalar app*.
- **iPhone (Safari):** botão Compartilhar → *Adicionar à Tela de Início*.

Na primeira rodada o app pede permissão para usar o microfone: aceite.

## Dicas de uso

- Use **Testar o microfone** antes do primeiro treino. Se ele não reconhece as notas, aumente a sensibilidade;
  se reconhece barulho, diminua.
- Abafe as outras cordas: o app escuta uma nota por vez.
- O microfone reconhece **qual nota** você tocou, mas não **em qual corda**: um C na casa 8 da 6ª corda
  tem exatamente o mesmo som que o C na casa 3 da 5ª. A corda pedida fica por sua conta.
- Sem microfone (ou num lugar barulhento), escolha **Eu mesmo confirmo**.
- As estatísticas ficam salvas só no aparelho. Use **Evolução → Exportar backup** de vez em quando.
