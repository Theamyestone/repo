# Minecraft rd-132211 for Kindle Colorsoft

Minecraft rd-132211 running full-screen on a jailbroken Kindle Colorsoft, with touch controls. The Linux image, Java, X11 and the game are all in one package.

## Install with KPM

    kpm add-repo https://theamyestone.github.io/repo/kpm/manifest.v2.json
    kpm update
    kpm -y install minecraft

Then open **Minecraft** from the Kindle Library.

## One-file installer

`minecraft.sh` contains the package. Run it on the Kindle as root:

    sh minecraft.sh

## Links

- KPM repo: https://theamyestone.github.io/repo/kpm/manifest.v2.json
- Package: https://theamyestone.github.io/repo/kpm/packages/minecraft/artifacts/minecraft_1.0.0_kindlehf.kpkg

## Needs

- Jailbroken Kindle Colorsoft with KPM
- WiFi and about 2 GB free on `/mnt/us`
