# bidama-angou

angou (暗号): number theory + classical ciphers

angou (暗号): a blue bidama: number theory + classical ciphers

## Use

In a project's Bluefile:

```
source("bidama-angou", "github:pleme-io/bidama-angou", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("angou", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/angou/angou.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/angou` with its history.
