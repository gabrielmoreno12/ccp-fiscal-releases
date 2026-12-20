# CCP Fiscal — Downloads oficiais

Canal de **instaladores Windows** do CCP Fiscal (NFS-e Nacional). O código-fonte fica em [ccp-fiscal-desktop](https://github.com/gabrielmoreno12/ccp-fiscal-desktop).

## Como baixar

1. Acesse [Releases](https://github.com/gabrielmoreno12/ccp-fiscal-releases/releases).
2. Escolha uma **versão estável** (sem a indicação *Pre-release*).
3. Baixe `CCP_Fiscal_Setup.exe`.
4. Execute o instalador e confirme a instalação.

O instalador inclui o aplicativo e as dependências. Não é necessário instalar Python. Senhas, certificado A1, XMLs e relatórios não são publicados neste repositório. Suas configurações locais permanecem em `%LOCALAPPDATA%\CCP-NFSe`.

## Versões de teste

Versões com a marca *Pre-release* são **beta**: destinam-se a testes e só entram na consulta automática quando o canal **Beta** está selecionado. Verifique cuidadosamente antes de executar, especialmente em computadores com dados reais de clientes.

## Integridade

Cada versão publica também `CCP_Fiscal_Setup.sha256`. É possível conferir no PowerShell:

```powershell
(Get-FileHash .\CCP_Fiscal_Setup.exe -Algorithm SHA256).Hash
```

Compare com o conteúdo do arquivo `.sha256` da mesma release.

## Publicação

O fluxo [Build e publicação](.github/workflows/publish.yml) utiliza Windows, executa testes, gera o instalador com PyInstaller + Inno Setup e publica seus arquivos. A automação lê o repositório de código-fonte; se ele for privado, configure no repositório de releases o secret `SOURCE_READ_TOKEN` (token de leitura somente do repositório de código-fonte). Nunca envie tokens para chats nem os coloque no código-fonte.

Para lançar uma versão estável, abra **Actions → Build e publicação → Run workflow**, informe uma tag sem sufixo beta (por exemplo, `v0.22`) e teste previamente a versão beta num Windows real.
