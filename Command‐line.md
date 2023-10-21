# Options
This section explains the Proteus command-line in depth, along with a list of available options that can be used when calling the CLI.

| Option | Name | Desc |
| --- | --- | --- |
| `-d`, `--dev` | Dev Mode | <br /> Specialized list of apps will appear instead of the installable list.<br />Also displays debugging prints. <br /> <br /> |
| `-h`, `--help` | Help | <br /> Display command help <br /> <br /> |
| `-i`, `--install` | Install | <br /> Installs one or multiple apps via command-line instead of launching the gui.<br /><br /> e.g.: `./proteus.sh -i curl -i "Github Desktop"`<br /> <br /> |
| `-n`, `--nullrun` | Dev: Null Run | <br /> Any of the installable applications selected will do a "fake" / null install. No actual install will take place. <br /> <br /> Only works without `-d` <br /> <br />  |
| `-q`, `--quiet` | Quiet | <br /> All logging will be disabled <br /> <br /> |
| `-s`, `--setup` | Setup | <br /> Install all Proteus prerequisites / dependencies <br /> <br /> |
| `-t`, `--theme [THEME]` | Theme | <br /> Switches the theme that the interface uses. <br /><br />`Adwaita`, `Adwaita-dark`, `HighContrast`, `HighContrastInverse`, `ZorinBlue-Light` [^3], `ZorinBlue-Dark` [^3] <br /> <br /> |
| `-v`, `--version` | Version | <br /> Version information <br /> <br />  |

<br />

# Sub Options
| Option | Desc | Options |
| --- | --- | --- |
| `--njs-ver` | <br /> Specifies the version of NodeJS to install. <br /> Required when using `-i NodeJS` <br /> <br /> | `16`, `18`, `20` |
| `--php-ver` | <br /> Specifies the version of PHP to install. <br /> Required when using `-i PHP` <br /> <br /> | `php7.3-fpm`, `php7.4-fpm`, `php8.1-fpm`, `php8.2-fpm` |

<br />

---

<br />
<br />
<br />
<br />

# Footnotes

[^1]: Only available if using `ZorinOS`