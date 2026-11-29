# Contributing

Thanks for your interest in contributing to `ansible-netplan`.

## Development setup

Use the Python version listed in this repository's CI workflow. Keep tools and
project dependencies inside a virtual environment; this avoids system Python
installation restrictions.

```sh
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --upgrade pip
python3 -m pip install -r requirements-dev.txt
uv pip install -r requirements.txt
ansible-galaxy collection install -r requirements.yml
prek install
```

## Making changes

1. Create a feature branch from `main`.
2. Make your changes following the existing conventions:
   - all role variables are prefixed with `netplan_`;
   - Ubuntu only; use `apt` for packages and `systemd_service` for services;
   - tag every task with `netplan` and the relevant feature name;
   - keep tasks idempotent and prefer modules over `command`/`shell`.
3. Run the checks locally:
   ```sh
   prek run --all-files
   ```
4. Test against the supported platforms:

   ```sh
   molecule test -s ubuntu2204
   molecule test -s ubuntu2404
   molecule test -s ubuntu2604
   ```

   (requires Docker; systemd-enabled Ubuntu 22.04, 24.04 and 26.04 images are used)

   A `default` alias points to this role's newest supported Ubuntu scenario. Bare
   `molecule test` runs that scenario; pass `-s <scenario>` to choose another. CI
   runs every supported scenario.

5. Open a pull request against `main` and describe what changed and why.

## Commit messages

Use [conventional commits](https://www.conventionalcommits.org/), e.g.
`fix: ...`, `feat: ...`, `chore(deps): ...`, matching the repository history.
