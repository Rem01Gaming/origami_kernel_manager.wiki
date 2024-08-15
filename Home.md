![Hero image](https://github.com/Rem01Gaming/origami_kernel_manager/blob/main/.assets/hero_img.jpg)

---

> Hi and welcome to Origami Kernel Manager wiki!

Origami Kernel Manager is a set of utilities for power users to tune, adjust, and manage the kernel parameters through the command line interface (CLI), specifically on termux. It aims to deliver a comprehensive solution for enhancing device performance and customization by providing various settings for kernel fine-tuning.

> [!IMPORTANT]
> As this project is designed to run under Termux CLI, we assumed you have knowledge about basic CLI commands before installing, if not maybe Franco Kernel Manager or other Kernel Managers is a better choice for you.

Let's get started:
- [Installation and running Origami Kernel Manager](#installation-and-running-origami-kernel-manager)
  - [Getting ready for installation](#getting-ready-for-installation)
  - [Installation with deb package](#installation-with-deb-package-recommended)
  - [Installation with make](#installation-with-make)
- [Updating Origami Kernel Manager to newer version](#updating-origami-kernel-manager-to-newer-version)
- [Uninstall Origami Kernel Manager](#uninstall-origami-kernel-manager)
- [Contribute to Origami Kernel Manager](#contribute-to-origami-kernel-manager)

## Installation and running Origami Kernel Manager
### Getting ready for installation
As we know Origami Kernel Manager runs on Termux CLI, first you need to install Termux. We highly recommended to install Termux from [GitHub release](https://github.com/termux/termux-app/releases) or [F-Droid](https://f-droid.org/en/packages/com.termux/) and **DO NOT** install from malicious website or files on random Telegram group (if you have one).

> [!CAUTION]
> **DO NOT** Install Termux from Play Store as it's deprecated and no longer supported. Please read [Termux Readme](https://github.com/termux/termux-app?tab=readme-ov-file#google-play-store-deprecated) for more info.

After Termux installed, the first you want to do is install the newest versions of all packages currently installed on the Termux. You can use the command below for it.
```bash
apt update && apt upgrade
```

And done! You are ready for install Origami Kernel Manager.

There's 2 method that you can choose to install Origami Kernel Manager.

### Installation with deb package (Recommended)
Just copy this command to Termux
```bash
rm -f ./origami-kernel.deb
apt install root-repo openssl jq wget -y
latest_release=$(curl -s "https://api.github.com/repos/rem01gaming/origami_kernel_manager/releases/latest" | jq -r ".tag_name")
wget https://github.com/Rem01Gaming/origami_kernel_manager/releases/download/$latest_release/origami-kernel.deb
apt install ./origami-kernel.deb
rm -f ./origami-kernel.deb
```

If installation success, you should see the output like this
![Screenshot_20240208-144937_Termux](https://github.com/Rem01Gaming/origami_kernel_manager/assets/85148357/1a33fbe6-da19-4201-986b-7209b49b813c)

## Installation with make
If you wanted the latest ever changes, you can use this method.

- Install additional dependencies
```bash
apt install git root-repo make -y
```

- Clone this repository
```bash
git clone https://github.com/Rem01Gaming/origami_kernel_manager
```

- Navigate to repo directory and install okm
```bash
cd origami_kernel_manager
make install-dependence
make install
```

## Uninstall Origami Kernel Manager
Uninstallation of Origami Kernel Manager is different depending on you method for installing.
If you installed Origami Kernel Manager with deb package, simply run `apt remove origami-kernel`. But in you using make method for installation you need to navigate to repository directory and run `make uninstall`

## Updating Origami Kernel Manager to newer version
For updating Origami Kernel Manager, you need to uninstall and reinstall with newer version. Check out [Uninstall Origami Kernel Manager](#uninstall-origami-kernel-manager).

Additionally, if you using make method for installation, run `git pull` on repository directory for checkout changes for newer version.

## Contribute to Origami Kernel Manager
Contributions are encouraged! Whether it's through issue submissions or pull requests, your input is valued in enhancing the Origami Kernel Manager.
