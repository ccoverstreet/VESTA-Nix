# Nix Flake for VESTA Crystal Viewer

The `vesta-viewer` in nixpkgs is broken due to gtk2 being deprecated in new releases. Added 26.05 as an input just for the gtk2 dependency. Most of the nix code is taken directly from that nixpkg.

## Usage

`nix run github:ccoverstreet/VESTA-Nix`
