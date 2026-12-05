# roartine-downloads

Versões compiladas do Roartine, um aplicativo com rotinas guiadas, agenda,
foco e notas locais.

## Prévia Linux 0.1.0

Pacotes x86_64 compilados e testados em Debian 13.

- [Baixar pacote Debian](https://github.com/soutatsukishiro/roartine-downloads/raw/refs/heads/linux-preview-0.1.0/Roartine-Linux-x64.deb)
- [Baixar AppImage](https://github.com/soutatsukishiro/roartine-downloads/raw/refs/heads/linux-preview-0.1.0/Roartine-Linux-x64.AppImage)
- [Baixar checksums SHA-256](https://github.com/soutatsukishiro/roartine-downloads/raw/refs/heads/linux-preview-0.1.0/SHA256SUMS.txt)

## Releases

O [histórico público](https://github.com/soutatsukishiro/roartine-downloads/releases)
reúne as versões estáveis, as notas e os checksums assinados quando publicados.
A prévia Linux acima já está disponível pelos links diretos.

- **Windows** — use Windows 10 ou 11 x64 com WebView2 e execute o instalador.
- **Linux** — use x86_64 com glibc 2.39 ou mais recente. Para o AppImage, torne o arquivo executável e tenha FUSE 2. Para o Debian, execute `sudo apt install ./Roartine-Linux-x64.deb`.
- **Android** — use Android 7.0 ou mais recente com WebView atualizado. Abra o APK pelo gerenciador de arquivos.

Para atualizar, feche o app e instale a nova versão por cima ou substitua o
AppImage. No Android, o APK precisa ter a mesma assinatura da instalação
anterior. Cada release inclui o manifesto `SHA256SUMS.txt` e sua assinatura.
