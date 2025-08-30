# Getting Started

Welcome to BmSDK! This guide will help you get up and running, whether you're a user looking to install script mods or a developer wanting to contribute to the project.

## 🚀 For Users (Installing Script Mods)

If you just want to run script mods in Batman: Arkham City, follow these simple steps:

### Prerequisites
- Batman: Arkham City (Epic Games Store version)
- .NET 8 SDK from [https://dotnet.microsoft.com/download](https://dotnet.microsoft.com/download)

### Installation
1. Download the latest release from the [releases page](../../releases/latest)
2. Extract the .zip file 
3. Copy both `Binaries` and `BmGame` folders to your game directory
   - Default location: `C:\Program Files\Epic Games\BatmanArkhamCity`
   - These folders should merge with existing ones in your game directory
4. That's it! BmSDK is now installed ✨

### Adding Script Mods
- Download script files (`.cs` files) from trusted sources
- Drop them into your `BmGame\Scripts` folder
- Launch the game and the scripts will automatically load

**⚠️ Security Note**: Script mods can potentially harm your computer. Only download and install scripts from trusted sources.

## 🛠️ For Developers (Contributing & Building)

Ready to dive into BmSDK development? Here's everything you need to know.

### Prerequisites
- .NET 8 SDK
- Visual Studio 2022
- Batman: Arkham City (EGS version only)

### First Time Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/etkramer/BmSDK.git
   cd BmSDK
   ```

2. **Build the generator**
   ```powershell
   .\Build.ps1 Prebuild
   ```

3. **Generate bindings**
   - Launch the game
   - Press 'P' to trigger the bindings generator

4. **Build the main SDK**
   ```powershell
   .\Build.ps1 Build
   ```

### Tips for New Contributors

- **Generated code**: Never manually edit files in `src/BmSDK/Generated/` - these are auto-generated and will be replaced on next generator run
- **Documentation**: Check the [wiki](../../wiki) for more detailed technical information

## 🎯 What's Next?

- **Users**: Check out example scripts in `BmGame/Scripts/` to see what's possible
- **Developers**: Explore the [wiki](../../wiki) for detailed API documentation and advanced topics
- **Everyone**: Join the [Arkham Workshop Discord](https://discord.gg/FN84a5MRsz) for community support

Happy modding! 🦇
