# Dinâmica Inventários — Releases

Canal público oficial de distribuição dos aplicativos Dinâmica Inventários.
Este repositório não contém código-fonte, dados de inventário, credenciais ou
chaves de assinatura.

## Arquivos oficiais

Cada release estável contém exatamente:

| Arquivo | Plataforma |
|---|---|
| `dinamica-mobile-android.apk` | Android |
| `dinamica-inventarios-setup-win-x64.exe` | Windows x64 |
| `SHA256SUMS.txt` | Verificação de integridade |

Use sempre a [release mais recente](../../releases/latest). Mobile e desktop
consultam este canal de forma anônima para exigir a mesma versão e oferecer a
atualização automática.

## Integridade

Antes de executar um instalador baixado manualmente, compare seu SHA-256 com o
arquivo `SHA256SUMS.txt` da mesma release. Os aplicativos fazem essa validação
automaticamente antes de abrir o instalador nativo.

As releases são produzidas localmente pela máquina autorizada, nunca pelo GitHub
Actions. O gerador exige que o código privado esteja na `main`, limpo e idêntico
ao `origin/main`; executa gates de contratos, banco, testes e cobertura, valida a
assinatura Android, gera os dois instaladores e só então envia os três arquivos
finais para este repositório.
