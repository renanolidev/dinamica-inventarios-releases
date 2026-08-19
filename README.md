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

As releases são produzidas pelo workflow do repositório privado de origem. Uma
tag só pode ser publicada quando aponta para o `HEAD` da branch principal e os
gates de contratos, banco, testes, cobertura, assinatura Android e instalador
Windows terminam com sucesso.
