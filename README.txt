APP PORTUGUES COM SUPABASE

1. Faz upload destes ficheiros para o teu servidor:
   - index.html
   - manifest.json
   - service-worker.js

2. Abre o site no browser.

3. Criar contas:
   - O codigo de criacao de conta esta no index.html:
     const CREATE_ACCOUNT_CODE = "PORTUGUES2026";
   - Muda esse valor se quiseres.

4. Supabase:
   - Ja esta configurado com o teu SUPABASE_URL e anon key.
   - A tabela esperada e user_progress, com RLS como ja criaste.

5. Importante:
   - Se no Supabase estiver ativa a confirmacao por email, o utilizador pode ter de confirmar o email antes de entrar.
   - Em frontend puro, o codigo de criacao de conta e uma barreira simples, nao seguranca absoluta.
