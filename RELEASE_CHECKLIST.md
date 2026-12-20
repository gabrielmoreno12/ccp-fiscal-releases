# Checklist para liberar uma versão estável

## Beta

1. Use o artefato do Windows build do commit em avaliação em uma máquina isolada.
2. Compare o SHA-256 do EXE com `CCP_Fiscal_Setup.sha256`.
3. Teste em Windows 10/11 x64, preferencialmente em computador de testes.
4. Verifique que o instalador funciona sem Python e que o atalho abre o aplicativo.
5. Confirme que as configurações existentes permanecem na pasta local do usuário.
6. Valide o tema claro/escuro, tamanhos de fonte e o botão **Diagnóstico**.
7. Com dados sintéticos e respostas simuladas, valide consulta individual e em lote para meses, empresas sem notas, canceladas, substituídas, retidas e download de XML.
8. Em **Configurações → Verificar atualizações**, teste a resposta quando não houver versão estável superior.
9. Verifique que o instalador é executado somente após consentimento, e que a consulta em andamento não é interrompida.
10. Confira se Windows Defender / SmartScreen não bloqueia injustificadamente o instalador. Não desative as proteções para testar.

## Publicação estável

Após validação e aprovação explícita do responsável, execute **Actions → Build e publicação → Run workflow** neste repositório. Informe uma tag inédita que coincida com APP_TAG e AppVersion. Use em `source_ref` o SHA completo testado. A publicação é manual e preserva as versões anteriores. A release estável aparece em `/releases/latest`, de onde o aplicativo consulta atualizações.

## Segurança

- Nunca compartilhe PFX, senhas, tokens, XMLs ou arquivos de clientes.
- Não divulgue beta como versão estável.
- Para código-fonte privado, configure `SOURCE_READ_TOKEN` apenas com permissão de leitura do repositório de origem.
- Considere assinatura Authenticode confiável antes de distribuição ampla, pois SHA-256 e GitHub Releases não substituem identidade verificada de editor.
