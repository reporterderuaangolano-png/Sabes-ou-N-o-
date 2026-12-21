# Sabes ou Não Sabes?

Jogo de perguntas sobre Angola. Uma só base de código (HTML, CSS e JavaScript sem dependências, em `src/`) serve todas as plataformas.

## Inventário
É uma aplicação só de frontend. Não existem backend, APIs, base de dados nem autenticação. As perguntas, os factos e as regras do jogo estão em `src/app.js`, e o estado de cada jogador fica no aparelho (`localStorage`).

## Estrutura
- `Dockerfile`, `docker-compose.yml`, `deploy/`, `docs/DEPLOY.md`: publicação num servidor externo.
- `src/`: aplicação (PWA offline: `manifest.webmanifest`, `sw.js`, `icons/`).
- `scripts/build.mjs`: gera `www/` e versiona a cache.
- `electron/`: invólucro de desktop (Windows, macOS, Linux).
- `capacitor.config.json`: invólucro Android e iOS.
- `tests/smoke.mjs`: testes automáticos (`npm test`).
- `.github/workflows/build.yml`: modelo de compilação em CI (por validar).

## Comandos
`npm test` · `npm run build:web` · `npm run serve` (http://localhost:8080) · `npm run desktop` · `npm run dist:win|mac|linux` · `npm run android` · `npm run ios`

## Requisitos por plataforma
- **Web/PWA:** qualquer alojamento estático com HTTPS (GitHub Pages, Netlify, Cloudflare Pages). Publicar a pasta `www/`.
- **Android:** Node 20+, JDK 21, Android Studio com SDK, `npx cap add android`, chave de assinatura (keystore) e conta Google Play Console. Enviar o `.aab`.
- **iOS:** macOS com Xcode atual, `npx cap add ios`, Apple Developer Program, certificados e perfis, App Store Connect. Só compila em macOS.
- **Windows:** compilar em Windows (ou CI). Instalador NSIS e versão portátil. Recomendado certificado de assinatura de código.
- **macOS:** compilar em macOS. Certificado «Developer ID Application» e notarização para distribuir fora da App Store; Mac App Store exige alvo e perfil próprios.
- **Linux:** compilar em Linux. AppImage e `.deb`.

## Antes de publicar
Definir `appId` (hoje `com.example.sabesounaosabes`), autor e site em `package.json` e `capacitor.config.json`; substituir os ícones provisórios (bandeira) por arte final; preparar capturas de ecrã; publicar a política de privacidade (modelo em `docs/`); rever o nome e a descrição para não usar marcas de terceiros.
