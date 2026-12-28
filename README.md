# Homebrew tap for Magic Switch

[Magic Switch](https://github.com/MegaManSec/magic-switch) is a menu bar app that moves Magic Keyboard, Magic Trackpad and Magic Mouse between two Macs.

Magic Switch is now in Homebrew's main cask repository, so this tap is no longer needed:

```sh
brew install --cask magic-switch
```

If you installed it from this tap, `brew update` should move it to the official cask for you. To switch by hand instead, run `brew uninstall --cask megamansec/tap/magic-switch`, then the command above. Your settings and pairing stay. Report problems at [MegaManSec/magic-switch](https://github.com/MegaManSec/magic-switch/issues).
