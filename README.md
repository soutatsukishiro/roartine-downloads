# roartine-downloads

Versões compiladas do Roartine, um aplicativo com rotinas guiadas, agenda,
foco e notas locais.

## Prévia Linux 0.1.0

Pacotes x86_64 compilados e testados em Debian 13.

- [Baixar pacote Debian](https://github.com/soutatsukishiro/roartine-downloads/raw/refs/heads/linux-preview-0.1.0/Roartine-Linux-x64.deb)
- [Baixar AppImage](https://github.com/soutatsukishiro/roartine-downloads/raw/refs/heads/linux-preview-0.1.0/Roartine-Linux-x64.AppImage)
- [Baixar checksums SHA-256](https://github.com/soutatsukishiro/roartine-downloads/raw/refs/heads/linux-preview-0.1.0/SHA256SUMS.txt)

## Última versão estável

[![Versão estável](https://img.shields.io/github/v/release/soutatsukishiro/roartine-downloads?label=vers%C3%A3o%20est%C3%A1vel)](https://github.com/soutatsukishiro/roartine-downloads/releases/latest)

| Plataforma | Download |
| --- | --- |
| Windows x86_64 | [Instalador .exe](https://github.com/soutatsukishiro/roartine-downloads/releases/latest/download/Roartine-Windows-x64.exe) |
| Linux x86_64 | [AppImage](https://github.com/soutatsukishiro/roartine-downloads/releases/latest/download/Roartine-Linux-x64.AppImage) · [Pacote .deb](https://github.com/soutatsukishiro/roartine-downloads/releases/latest/download/Roartine-Linux-x64.deb) |
| Android | [APK para ARM32, ARM64 e x86_64](https://github.com/soutatsukishiro/roartine-downloads/releases/latest/download/Roartine-Android-universal.apk) |

Esses endereços passam a servir arquivos após a primeira publicação. Todas as
versões, notas de versão e checksums estão em [Releases](https://github.com/soutatsukishiro/roartine-downloads/releases).

- **Windows** — use Windows 10 ou 11 x64 com WebView2 e execute o instalador.
- **Linux** — use x86_64 com glibc 2.39 ou mais recente. Para o AppImage, torne o arquivo executável e tenha FUSE 2. Para o Debian, execute `sudo apt install ./Roartine-Linux-x64.deb`.
- **Android** — use Android 7.0 ou mais recente com WebView atualizado. Abra o APK pelo gerenciador de arquivos.

Para atualizar, feche o app e instale a nova versão por cima ou substitua o
AppImage. No Android, o APK precisa ter a mesma assinatura da instalação
anterior. Cada release inclui o manifesto `SHA256SUMS.txt` e sua assinatura.
