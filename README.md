# Image Sonification

CLI Prototype for Sonovera.

## Usage

1. Upload image:

```sh
cargo run -- --image <original_file>
```

2. Input image to compare:

```sh
cargo run -- --image <edited_file> --verify-against "<hash_of_original_file>"
```
