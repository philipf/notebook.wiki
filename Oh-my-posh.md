# Installation

All information here: https://ohmyposh.dev/

## Install Nerdfonts

https://github.com/ryanoasis/nerd-fonts/releases/

## Update Console font
1. Run Powershell and Pwsh with admin rights and update font to *Meslo LGM NF*
2. Update Windows Terminal appearance to use *Meslo LGM NF*

## Install to various shells
```powershell
Install-Module oh-my-posh -Scope CurrentUser
```

# Configure

To view available options
```powershell
Get-PoshThemes
```

Set to selected font
```powershell
code $PROFILE
```
and set to
```
Set-PoshPrompt powerlevel10k_lean
```

