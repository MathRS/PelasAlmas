# PelasAlmas

App Android e iOS de lembretes das penitências pelas almas (Jovens Sarados).

- `pelas-almas/`: o app (Expo). Testes: `cd pelas-almas && npm install && npx jest`.
- `regras/`: regras embutidas, modelos das planilhas, editor do Apps Script e o guia `regras/COMO-EDITAR.md`.
- `docs/superpowers/`: design e plano de construção.

## Testar no iPhone (widget e Atalhos)

Precisa do Apple Developer Program e de uma conta grátis em expo.dev. Não precisa de Mac.

1. Em `pelas-almas/app.json`, dentro de `"ios"`, coloque `"appleTeamId": "SEU_TEAM_ID"` (o Team ID
   aparece em developer.apple.com → Account → Membership details). Sem ele o widget não é assinado.
2. `cd pelas-almas && npm install && npm install -g eas-cli && eas login`
3. `eas device:create`: abra o link em cada iPhone de teste (Safari) para registrá-lo.
4. `eas build -p ios --profile preview`: no fim vem um link/QR para instalar nos iPhones registrados.

Para o TestFlight (sem registrar aparelhos): `eas build -p ios --profile production` e depois
`eas submit -p ios`. Para Android, `eas build -p android --profile preview` gera um APK.
