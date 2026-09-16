# ISO Package Manager

A desktop app (Windows, Linux, macOS) for finding, managing, downloading and mounting `.iso` files – with a GUI and a terminal mode.

## Quick links
- **Download:** [Latest release](https://github.com/Anviktor2411/iso-package-manager/releases/latest)
- **Theme Shop:** https://anviktor2411.github.io/iso-package-manager/
- **Source & docs:** [README](https://github.com/Anviktor2411/iso-package-manager#readme)
- **Report a bug:** [Issues](https://github.com/Anviktor2411/iso-package-manager/issues)

## Which file do I download?
| System | File |
| --- | --- |
| Windows | `ISO.Package.Manager.exe` |
| Ubuntu / Debian | `iso-package-manager_0.9_amd64.deb` → `sudo apt install ./iso-package-manager_0.9_amd64.deb` |
| Other Linux | `iso-package-manager-glibc-2.35` → `chmod +x` and run |
| Anything with Python 3.10+ | `iso-package-manager-0.9.pyz` |

## Themes
- Pick a theme from the **Theme** menu (4 built-in + 5 included packs)
- Get more from the [Theme Shop](https://anviktor2411.github.io/iso-package-manager/)
- Install one: `python tools/ipmtheme.py install my-theme.ipmtheme.zip`, or copy the `.json` into the `themes` folder next to the app
- Make your own: the editor on the website, or `python tools/theme_editor.py`
- Format reference: [THEME_FORMAT.md](https://github.com/Anviktor2411/iso-package-manager/blob/main/docs/THEME_FORMAT.md)

## Sharing a theme
1. Open the Theme Shop → **Upload**
2. Add your `.ipmtheme.json` and a screenshot → **Continue on GitHub**
3. After review it is added to the shop automatically

## Terminal mode
    iso-package-manager --cli search ubuntu -n 5
    iso-package-manager --cli list
    iso-package-manager --cli themes --preview