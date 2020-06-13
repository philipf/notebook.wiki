## Install stow
```bash
sudo apt install stow

git clone git@github.com:philipf/.dotfiles.git
```

## Adopt (first run)
Move existing dotfiles into custom directory structure

### Dry run (-n switch)
```bash
stow --adopt -vnt ~ *
```

### Actual run
```bash
stow --adopt -vt ~ *
```
