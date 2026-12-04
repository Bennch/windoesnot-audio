<p align="center">
  <img src="docs/brand/windoesnot-logo-dunkel.png#gh-light-mode-only" alt="WinDoesNot" width="320">
  <img src="docs/brand/windoesnot-logo-hell.png#gh-dark-mode-only" alt="WinDoesNot" width="320">
</p>

# WinDoesNot Audio

System-wide sound effects for the [WinDoesNot](https://windoesnot.me) desktop: equalizer, bass enhancer,
compressor, limiter, noise reduction for the microphone, convolver and many more, applied to every
application through PipeWire. It is a fork of [Easy Effects](https://github.com/wwmm/easyeffects) by
Wellington Wallace and the Easy Effects team (GPL-3.0-or-later; licence and credits stay).

![WinDoesNot Audio](docs/images/windoesnot-audio.png)

## What is different from Easy Effects

- Own application identity `me.windoesnot.Audio` (D-Bus names, desktop file, icons) so it can live next to
  a stock Easy Effects.
- Follows the desktop settings live: language, light/dark, accent colour (real KDE colour scheme, no palette hack),
  German interface complete; WinDoesNot wordmark in the header, opens on the players page.
- Starts as a background service without a window: the volume panel and the media window of the desktop
  switch the effects on and off and load presets (`easyeffects --service-mode --hide-window`).
- Upstream CI workflows, donation and sponsor links removed; About, help and bug links point here.
- Built with generic x86-64 flags so it runs on old CPUs too.

The signal processing is Easy Effects' own. Plugin documentation and the preset format are unchanged.

## Upstream documentation (Easy Effects)

## History and window preview

This application was formerly known as **PulseEffects**, but it was renamed to **Easy Effects** after it started to use GTK4 and
GStreamer usage was replaced by native PipeWire filters. And eventually the whole application was ported from GTK4 to
a combination of Qt, QML and KDE/Kirigami frameworks.

![GitHub Light](src/contents/docs/images/easyeffects-light-screenshot-1.png#gh-light-mode-only)
![GitHub Light](src/contents/docs/images/easyeffects-light-screenshot-2.png#gh-light-mode-only)
![GitHub Light](src/contents/docs/images/easyeffects-light-screenshot-3.png#gh-light-mode-only)

![GitHub Dark](src/contents/docs/images/easyeffects-dark-screenshot-1.png#gh-dark-mode-only)
![GitHub Dark](src/contents/docs/images/easyeffects-dark-screenshot-2.png#gh-dark-mode-only)
![GitHub Dark](src/contents/docs/images/easyeffects-dark-screenshot-3.png#gh-dark-mode-only)

## Effects available

The user has full control over the effects order. Just use the up/down arrows
next to the effect labels on the left side.

<details>
<summary>See the full list of available effects</summary>
<p>

- Autogain
- Autotune
- Bass enhancer
- Bass loudness
- Compressor
- Convolver
- Crossfeed
- Crosstalk canceller
- Crusher
- Crystalizer
- De-esser
- Delay
- Deep noise remover
- Echo canceller
- Equalizer
- Exciter
- Expander
- Filter (low-pass, high-pass, band-pass and band-reject modes)
- Gate
- Harmonizer
- Level meter
- Limiter
- Loudness
- Maximizer
- Multiband compressor
- Multiband gate
- Noise reduction
- Pitch shift
- Reverberation
- Speech processor
- Stereo tools
- Voice Suppressor

</p>
</details>

Some packages do not provide all plugin packages by default. In case some effects are not available,
ensure you have the following installed on your system:

<details>
<summary>Dependencies</summary>
<p>

Plugins needed for effects:

- [Linux Studio plugins](https://lsp-plug.in/). Version 1.1.24 or higher.
- [Calf Studio plugins](https://calf-studio-gear.org/). Version 0.90.1 or higher.
- [Libebur128](https://github.com/jiixyj/libebur128). For auto gain and Level meter.
- [ZamAudio plugins](https://www.zamaudio.com/). For maximizer.
- [Zita-convolver](https://kokkinizita.linuxaudio.org/linuxaudio/). For convolver.
- [MDA](https://gitlab.com/drobilla/mda-lv2). For bass loudness.
- [SpeexDSP](https://www.speex.org/). For speech processor.
- [SoundTouch](https://www.surina.net/soundtouch/). For pitch shift.
- [RNNoise](https://gitlab.xiph.org/xiph/rnnoise). For noise reduction.
- [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet). For deep noise remover.
- [HushMic](https://github.com/Fovty/hushmic). For DPDFNet noise remover.
- [x42-plugins](https://x42-plugins.com/) For autotune.
- [Rakarrack Plus](https://github.com/Stazed/rakarrack-plus). For harmonizer.

Other dependencies include:

- [libsamplerate](http://www.mega-nerd.com/SRC/index.html)
- [libsndfile](http://www.mega-nerd.com/libsndfile/)
- [libbs2b](https://sourceforge.net/projects/bs2b/files/libbs2b/)
- [libmysofa](https://github.com/hoene/libmysofa/)
- [fftw](https://fftw.org/)
- [nlohmann json](https://github.com/nlohmann/json)
- [tbb](https://www.threadingbuildingblocks.org)

</p>
</details>

## Installation

### Distribution-specific packages

Most up-to-date Linux distributions have an `easyeffects` package that can be installed with the distribution package manager.
See [the wiki](https://github.com/wwmm/easyeffects/wiki/Package-Repositories) for a full list.

### Flatpak

Alternatively, click here to install via Flatpak:

<p>
  <a href='https://flathub.org/apps/com.github.wwmm.easyeffects'>
    <img width='240' alt='Get Easy Effects on Flathub' src='https://flathub.org/api/badge?svg&locale=en'/>
  </a>
</p>

Flatpak packages support most Linux distributions and are sandboxed. The Easy Effects Flatpak package also includes all available plugins.

If your distribution does not yet include packages required to build Easy Effects, Flatpak is a convenient option.

## Warning

**Do NOT set** Easy Effects virtual devices as your default audio input/output.
Easy Effects is designed assuming that your hardware stays as default device.

## Help

A comprehensive set of help pages are included in the application itself, accessed via the hamburger menu in the top right.
If the help pages are inaccessible ensure the [yelp](https://gitlab.gnome.org/GNOME/yelp) package is installed.

The latest version of the help pages can also be read [here](https://wwmm.github.io/easyeffects).

## Changelog

For information about changes between versions, take a look at our [changelog](src/contents/docs/community/CHANGELOG.md)

## Frequently asked questions

Take a look at our [FAQ](https://github.com/wwmm/easyeffects/wiki/FAQ) to see
if you are facing a known issue.

## Community presets

See the wiki: [Community presets](https://github.com/wwmm/easyeffects/wiki/Community-presets)

This page also has instructions for converting PulseEffects presets to Easy Effects presets.

Guildelines for package maintainers: [Guidelines](src/contents/docs/community/COMMUNITY_PRESETS_GUIDELINES.md)

## Command-line options

See the wiki: [Command Line Options](https://github.com/wwmm/easyeffects/wiki/Command-Line-Options)

## GNOME Shell extension

See the wiki: [Preset Selector GNOME Extension](https://github.com/wwmm/easyeffects/wiki/Preset-Selector-GNOME-Extension)

## Reporting bugs

See the wiki: [Reporting Bugs](https://github.com/wwmm/easyeffects/wiki/Reporting-bugs)

## Translating Easy Effects

See the wiki's [Translating Easy Effects](https://github.com/wwmm/easyeffects/wiki/Translating-EasyEffects) article for detailed instructions.

## Installing from source

To install from source, see the wiki's [Installing from Source](https://github.com/wwmm/easyeffects/wiki/Installation-from-Source)
article for detailed instructions.

## CI artifacts

Flatpak bundles and Arch packages for testing and development purposes are built for PRs and pushes to master.
See the [installation instructions](https://github.com/wwmm/easyeffects/wiki/Package-Repositories#ci-artifacts).

## License

Easy Effects is licensed under GNU General Public License version 3 or later.
See the [LICENSE](https://github.com/wwmm/easyeffects/blob/master/LICENSE) file.
