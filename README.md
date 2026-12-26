<h1 align="center">w32x</h1>

<p align="center">
  Aplicativos nativos para Windows 11 em Rust e egui.
</p>

<p align="center">
  <img alt="Rust stable" src="https://img.shields.io/badge/Rust-stable-DEA584?style=flat-square&logo=rust&logoColor=white">
  <img alt="Windows 11 x64" src="https://img.shields.io/badge/Windows%2011-x64-0078D4?style=flat-square&logo=windows11&logoColor=white">
  <img alt="egui 0.36.2" src="https://img.shields.io/badge/egui-0.36.2-FF6B2B?style=flat-square">
  <img alt="Tema carvão e âmbar" src="https://img.shields.io/badge/tema-0C0B0A%20%2F%20FF6B2B-181717?style=flat-square">
</p>

## Sobre

Faço aplicativos desktop nativos para Windows 11: Rust com alvo MSVC, interface em egui/eframe 0.36.2, Win32 direto, sem Electron, sem backend hospedado e sem telemetria. O executável carrega ícone e manifesto pelo `build.rs`, usa acrílico do DWM e segue o mesmo padrão visual em todos os apps: tema carvão (`#0C0B0A`), acento âmbar (`#FF6B2B`), tipografia Bahnschrift e Consolas, ícones Lucide.

O interesse é o que o Windows não mostra na tela: boot e particionamento, limites de energia da APU, upscaling em jogos, limpeza, privacidade e ajustes do sistema.

## Projetos

| Projeto | O que faz | Feito com |
| --- | --- | --- |
| **[ThermalStrike](https://github.com/w32x/ThermalStrike)** | Controle térmico e de energia para APUs Ryzen Rembrandt no Windows 11. Lê temperatura, potência e clock pelo SMU via PawnIO e reaplica o perfil escolhido (STAPM, FAST, SLOW, tetos de temperatura e limites de VRM) a cada 3 segundos. | Rust, egui, PawnIO |
| **WinBoot** | Unidade de boot ou recuperação (WinPE), dual-boot e atualização do Windows 11 a partir de uma ISO, com `diskpart`, `dism`, `7z` e `bcdedit`. | Rust, egui |
| **OptiScaler** | Instala, atualiza e remove o OptiScaler e os componentes oficiais (Fakenvapi, FSR 4, DLSSG to FSR3, OptiPatcher, DLSS Enabler) na pasta de cada jogo, com backup dos arquivos originais. | Rust, egui |
| **ByteClean** | Limpeza, desempenho, privacidade e ajustes do Windows 11: limpeza de disco, Modo Jogo, triturador de arquivos em 3 passes, motor YARA próprio, catálogo de telemetria e reversão por item. | Rust, egui |
| **UiDlls** | DLLs de interface com ABI C: AcrylicBackdrop em C, VoidDock, VoidSettings e VoidInput em Rust, núcleo compartilhado `ui-core` e host de demonstração. | C, Rust |
| **Cemo** | Cliente do repositório de arquivos CEMO: lista os dias, baixa apenas o que for marcado, descompacta ZIPs, pula duplicados por SHA-256 e guarda a marca do último dia. | Rust, egui, tokio |

Os repositórios de WinBoot, OptiScaler, ByteClean, UiDlls e Cemo estão em preparação para publicação; por enquanto só o ThermalStrike está no GitHub.

## Stack

- Rust stable, alvo `x86_64-pc-windows-msvc`, egui/eframe 0.36.2, `build.rs` para ícone e manifesto.
- Win32 direto via `windows-sys`: DWM, bandeja, janela sem borda, `GetSystemTimes`.
- SMU e PawnIO no ThermalStrike, YARA no ByteClean, CDP e WebDriver BiDi no login do Cemo.

<p align="center">
  <a href="https://github.com/w32x"><img alt="GitHub w32x" src="https://img.shields.io/badge/GitHub-w32x-181717?style=flat-square&logo=github&logoColor=white"></a>
</p>
