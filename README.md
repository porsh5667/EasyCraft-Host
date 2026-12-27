# EasyCraft Host

**Your world. Your rules.**

A lightweight Windows desktop application for hosting Minecraft servers on your own computer. Created by **porsh5667**.

- Java Edition: Vanilla, Paper, Purpur and Fabric
- Bedrock Edition and Java/Bedrock crossplay via Geyser
- SMP player management, ranks, clans, worlds and plugins through EasyCraft Core
- Modrinth search, Guardian diagnostics, Time Machine backups and server toolkit
- Thai and English interface, multiple themes, local-first server data

## Version 1.0.2 — Studio

Windows x64, self-contained .NET 8 runtime. The full ZIP and update ZIP are available under Releases. Extract the entire package, then open `EasyCraftHost.exe`. Stop the server and back up your data before an update. Java is required for Java servers; Bedrock uses its official dedicated server.

- [Complete user guide (TH/EN)](GUIDE-TH-EN.md)
- [Verification report](VERIFICATION-1.0.2.md)
- [Source archive](EasyCraftHost-1.0.2-Source.zip): C# WPF host, Java plugin, source assets, documentation and build scripts.
- [SHA-256 checksums](SHA256SUMS.txt)
- [Official website](https://easycraft-host.steadylemon2048.chatgpt.site/)

The source archive can be extracted into a separate folder; its `BUILD-WINDOWS.cmd` contains the Windows build entry point. Actual Windows and multiplayer stress-test coverage is documented in the verification report. No capacity guarantee is implied.

## License

[MIT](LICENSE) for the project's source code; see the source archive for separate artwork and bundled component notices. Not affiliated with Mojang or Microsoft.
