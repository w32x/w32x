# w32x

Ferramentas nativas para Windows 11 em Rust e egui. Nada de Electron: o app é um `.exe` e fala direto com o Win32.

O visual é sempre o mesmo: carvão (`#0C0B0A`) com acento âmbar (`#FF6B2B`), acrílico do DWM, ícones Lucide, Bahnschrift e Consolas.

## Projetos

- **[ThermalStrike](https://github.com/w32x/ThermalStrike)**: limite de energia e temperatura para APU Ryzen mobile (Rembrandt). Lê o SMU pelo PawnIO e reaplica o perfil a cada 3 segundos, porque o firmware volta ao padrão quando o PC fica ocioso. A tela BOOST mostra temperatura, potência e clock ao vivo.

- **[ByteClean](https://github.com/w32x/ByteClean)**: faxina e ajustes do Windows 11. Limpeza de temporários, duplicados por SHA-256, arquivos grandes, pastas vazias e triturador em 3 passes. Também tem Modo Jogo, varredura com motor YARA próprio, catálogo de telemetria e tweaks do sistema com backup para reverter.

- **[OptiScaler](https://github.com/w32x/OptiScaler)**: instala, atualiza e remove o OptiScaler e seus extras nos jogos que encontra. Acha as instalações em Steam, Epic, GOG, EA, Ubisoft, Xbox e outras, baixa os componentes oficiais do GitHub e guarda backup das DLLs originais.

Rust stable (MSVC) · egui/eframe 0.36.2 · windows-sys · `build.rs` com ícone e manifesto
