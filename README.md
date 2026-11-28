# LOSATEC APK

Canal público de distribuição do **LOSATEC Launcher**, aplicativo Android usado nos coletores da FR Distribuição. Os instaladores assinados ficam em **Releases → Assets**.

**[Baixar LOSATEC Launcher 1.5.17 para Android](https://github.com/lucasmil97-hub/LOSATEC-APK/releases/download/v1.5.17/LOSATEC-Launcher-1.5.17-Release.apk)**

| Dados da release | Valor |
| --- | --- |
| Tag | `v1.5.17` |
| Arquivo | `LOSATEC-Launcher-1.5.17-Release.apk` |
| Código de versão | `35` |
| Pacote | `com.losatec.launcher` |
| Requisito | Android 10 ou superior |
| SHA-256 do APK | `3f93f87c79126ad616ef30d721ce75e03ccad8450cddbe1d9bee5d1e603e8788` |

[Notas da versão](https://github.com/lucasmil97-hub/LOSATEC-APK/releases/tag/v1.5.17) · [Todas as releases](https://github.com/lucasmil97-hub/LOSATEC-APK/releases)

## O que mudou na 1.5.17

O login por matrícula e PIN agora é obrigatório para qualquer número de coletor antes de abrir os aplicativos. Na primeira instalação, use o escudo ADM para configurar o Guardian por QR.

O Launcher exige novo PIN após reiniciar o coletor e na virada do dia em Brasília. A sessão seguinte ganha uma nova entrada no histórico do Guardian. Quando há encerramento remoto autorizado, o Launcher também verifica a revogação ao recuperar a conexão. A virada do dia foi validada no COLETOR 65 com o WMS aberto no Chrome.

## Instalar ou atualizar

1. Abra o link de download no coletor ou transfira o APK para ele. Na página da release, selecione o arquivo com extensão `.apk` em **Assets**.
2. Abra o APK e confirme a instalação. Em aparelho já configurado, escolha **Atualizar** para preservar os dados locais. Se o Android indicar conflito de assinatura, confira a origem do APK instalado com o ADM antes de prosseguir.
3. Em coletor novo, selecione o Launcher como tela inicial, configure os aplicativos permitidos no ADM e leia o QR do equipamento para vincular o aparelho ao Guardian.
4. Faça login com a matrícula e o PIN. No primeiro acesso, solicite ao ADM o código temporário para criar o PIN. Confirme o identificador do aparelho e a primeira comunicação no Guardian.

## Conferir o download

No PowerShell, execute o comando na pasta do arquivo e compare o resultado com o SHA-256 da tabela acima.

```powershell
Get-FileHash .\LOSATEC-Launcher-1.5.17-Release.apk -Algorithm SHA256
```

## Manutenção

O código e o fluxo de assinatura ficam no **LOSATEC-APP**. Para publicar uma nova versão, obtenha o APK assinado do build aprovado, crie a tag correspondente neste repositório, anexe o APK à release e atualize o link, o código de versão e o SHA-256 deste README.

[Código-fonte e instruções de build](https://github.com/lucasmil97-hub/LOSATEC-APP) · [Documentação operacional do Guardian](https://github.com/lucasmil97-hub/LOSATEC-GUARDIAN/tree/feat/guardian-v18-qr-cofre)
