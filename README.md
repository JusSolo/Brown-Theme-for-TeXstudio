# Brown Theme for TeXstudio

A warm dark theme for writing LaTeX. Use the editor profile on its own or add the optional interface stylesheet.

![Illustrated LaTeX example and Brown Theme palette](TexStudio.png)

The preview illustrates the palette. Actual rendering depends on your TeXstudio version, platform, font and Qt style.

## Install the editor colors

1. Save a backup with **Options → Save Profile**. Keep it outside this repository.
2. Choose a dark interface style such as **Orion Dark** in **Preferences → General** on macOS or **Options → Configure TeXstudio → General** on other systems.
3. Use **Options → Load Profile** and select [Brown_perfil.txsprofile](Brown_perfil.txsprofile).
4. Open a LaTeX file and check the highlighting. If the colors do not appear, restart TeXstudio and check that the dark scheme is active.

The profile contains dark syntax formats only. It does not set your compiler, dictionary or line numbering. If you want line numbers, search for “line numbers” in the preferences and choose **All line numbers**. Enable advanced options if needed.

## Install the optional interface colors

Download and extract the repository. Close TeXstudio before copying files. Locate the folder containing your active `texstudio.ini`. Back up any existing `stylesheet.qss` first. The profile backup does not include this separate file.

### macOS and Linux

Open a terminal in the extracted folder containing [Brown_stylesheet.qss](Brown_stylesheet.qss). For the usual settings location, run the following command. It asks before overwriting an existing file.

```sh
cp -i ./Brown_stylesheet.qss "$HOME/.config/texstudio/stylesheet.qss"
```

### Windows

Open `%APPDATA%\texstudio` in File Explorer. Copy `Brown_stylesheet.qss` there and rename the copy to `stylesheet.qss`. Turn on file name extensions to avoid a double extension.

### Portable or custom installations

Copy `Brown_stylesheet.qss` next to your active `texstudio.ini` and rename the copy to `stylesheet.qss`.

Restart TeXstudio. The stylesheet requests 10 pt line numbers. Some builds calculate the size and margin width internally.

## Restore your previous theme

Close TeXstudio. Remove the installed `stylesheet.qss` and restore your original stylesheet if you had one. Reopen TeXstudio and load your saved profile. Restore your previous interface style if needed.

## Contributing

Include your operating system, TeXstudio version and interface style when reporting a visual issue. Remove private paths and document names from screenshots and exported profiles before sharing them.

