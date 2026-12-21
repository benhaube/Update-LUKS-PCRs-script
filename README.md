<p align="center">
  <img alt="Project logo" src="assets/logo.png" width="400">
</p>

<p>
  <h1 align="center">
    Update LUKS PCRs Script
  </h1>
</p>

This Bash script automates the process of clearing TPM PCRs from the LUKS header, registering new PCRs, and regenerating the initramfs. As a Fedora user it became a pain to manually complete this process every time the kernel gets updated, so I wrote this script to make the process easier. This is a full-featured script with a help message, error logging, and checks for proper command syntax. Unfortunately, for the moment, this script will only work on distributions that use `dracut` for regenerating the initramfs. If people find this script useful and I have enough time, I might add the ability to use `mkinitramfs` to regenerate the initramfs, but I have not gotten that far yet. 

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/update-pcrs-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/update-pcrs-light.png">
    <img alt="Screenshot of update-pcrs script output" src="assets/update-pcrs-light.png">
  </picture>
</p>

## Prerequisite

**In oder to run this script your system needs to meet the following requirements:**

+ A volume encrypted with **LUKS2** format. LUKS(1) volumes will not work. You can check this with the following command:

    ``` bash
    cryptsetup luksDump /dev/your_device
    ```

+ An active **TPM2** chip.
+ Packages:
    + `systemd-cryptenroll`
    + `tpm2-tss` or `sd-encrypt`
    + `dracut`
+ You will need to configure `/etc/crypttab` to tell the boot process to use the TPM2 chip.
    + If your `/root` volume is encrypted you will need to edit the `/etc/default/grub` config file.
    + Instructions for this process can be found [here](https://github.com/benhaube/Linux-Configuration-Tutorials/blob/main/Security/Unlock_LUKS_TPM2.md).

## Install

1. Clone the Github repo:

    ``` bash
    git clone https://github.com/benhaube/Update-LUKS-PCRs-script.git
    ```

2. Enter the directory:

    ``` bash
    cd Update-LUKS-PCRs-script/
    ```

3. Copy the file `update-pcrs` to the `/usr/local/bin/` directory:

    ``` bash
    sudo cp update-pcrs /usr/local/bin/
    ```

4. Set the execution permission for the `update-pcrs` script:

    ``` bash
    sudo chmod +x /usr/local/bin/update-pcrs
    ```

5. You can now run the script (with `sudo`) from any directory:

    ``` bash
    sudo update-pcrs [options] /dev/your_luks_device [optional_pcrs_list]
    ```
