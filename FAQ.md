The most popular errors, hints, and their solutions are covered in this section.

## zsh: command not found: yatr

This can happen if you do not have the path to the `GOPATH/bin` folder specified in the `PATH` environment variable.

Solution:

```bash
export PATH="$PATH:$(go env GOPATH)/bin"
```