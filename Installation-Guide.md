## Overview

This guide provides step-by-step instructions for installing the necessary dependencies to run the Tibetan Singing Bowl Simulations project. The instructions are tailored for macOS, Linux, and Windows.

## Csound

### macOS

1. Install Homebrew if not already installed:

```zsh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

2. Install Csound via Homebrew:

```zsh
brew install csound
```

### Linux (Debian/Ubuntu)

1. Update your package list:

```bash
sudo apt-get update
```

2. Install Csound:

```
sudo apt-get install csound
```

### Windows

1. Download the Csound installer from the [official website](https://csound.com/download.html).

2. Run the installer and follow the prompts to complete the installation.

3. Add the Csound bin directory to your system's PATH environment variable.


## FAUST

### macOS/Linux/Windows

1. Download the latest release from the [FAUST GitHub repository](https://github.com/grame-cncm/faust/releases).

2. Extract the package and navigate to the directory.

3. Run the following commands:

```
make
```

```
sudo make install
```

## Python 3.9

### macOS

```
brew install python@3.9
```

### Linux (Debian/Ubuntu)

1. Update your package list:

```
sudo apt-get update
```


2. Install Python 3.9:

```
sudo apt-get install python3.9
```


### Windows

1. Download Python 3.9 from the [official website](https://www.python.org/downloads/release/python-390/).

2. Run the installer and ensure that "Add Python to PATH" is checked.

3. Verify the installation:

```
python --version
```

## REAPER

### macOS & Windows

1. Download REAPER from the official website.

2. Install REAPER following the installer prompts.

3. Launch REAPER and ensure it is working correctly.

### Linux

1. Download the Linux version of REAPER from the official website.

2. Extract the tarball and run the install-reaper.sh script:

```
./install-reaper.sh
```

3. Follow the installation prompts.

## Make or GNU Make

### macOS

1. Make is pre-installed on macOS. However, if you encounter issues, you can install GNU Make via Homebrew:

```
brew install make
```


### Linux

2. Make is usually pre-installed on most distributions. If not, you can install it using:

```
sudo apt-get install build-essential
```


### Windows

1. Install make using a package manager like [Chocolatey](https://chocolatey.org/):

```
choco install make
```

2. Alternatively, you can use GnuWin to install GNU Make.

## Conclusion

Once you have completed the installation steps for your operating system, you should be ready to run the Tibetan Singing Bowl Simulations project. If you encounter any issues during installation, consult the [FAQ](https://github.com/DMGiulioRomano/tibetan-singing-bowl-simulations/wiki/_new#) or reach out for support.