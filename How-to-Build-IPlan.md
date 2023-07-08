# How to Build IPlan
This page explained how to build IPlan in different ways.

## Gnome Builder
Building with Gnome Builder is straightforward just clone the repository and press the run button.
```bash
git clone https://github.com/iman-salmani/iplan.git
```

## Flatpak Builder
1. Install Flatpak Builder (flatpak-builder package available in most distributions)
- Fedora
    ```sh
    sudo dnf install flatpak-builder
    ```

- Ubuntu and Debian-based distributions
    ```sh
    sudo apt install flatpak-builder
    ```

- Arch
    ```sh
    sudo pacman -S flatpak-builder
    ```

2. Install Dependencies

    ```sh
    flatpak install runtime/org.gnome.Sdk/x86_64/44 runtime/org.freedesktop.Sdk.Extension.rust-stable/x86_64/22.08 runtime/org.gnome.Platform/x86_64/44
    ```

3. Clone the Repository and Move to Project Directory

    ```sh
    git clone https://github.com/iman-salmani/iplan.git && cd iplan
    ```

4. Build!

   ```sh
   flatpak-builder _build ir.imansalmani.IPlan.Devel.json
   ```
5. Run!

   ```
   flatpak-builder --run _build ir.imansalmani.IPlan.Devel.json iplan
   ```