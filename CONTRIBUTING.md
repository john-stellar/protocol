# How to contribute

👍🎉 First off, thanks for taking the time to contribute! 🎉👍

Check out the [Stellar Contribution Guide](https://github.com/stellar/.github/blob/master/CONTRIBUTING.md) for details
on contributing to stellar-core and Stellar's other repositories, especially with regard to our code of conduct and
contributor license agreement.

# CAP Contribution Process

CAPs deal with changes to the core protocol of the Stellar network.

Please see the contribution process outlined in [the core folder](core/README.md).

# SEP Contribution Process

SEPs deal with changes to the standards, protocols, and methods used in the ecosystem built on top of the Stellar
network.

Please see the contribution process outlined in [the ecosystem folder](ecosystem/README.md).

# Proposed STP Contribution Process

Stellar Tokenomics Proposals (STPs) are a suggested documentation process for native-lumen economic
policy, not an adopted authority to change consensus rules or direct funds. See the
[proposed STP process](lumens/README.md) and [draft template](stp-template.md). Any STP requiring
protocol changes must separately follow the CAP process; any allocation of funds controlled by an
external entity requires that entity's authorization.

Please run `./bin/prettier.sh` or `yarn sep-prettify` (if your OS doesn't have sh) before submitting
your PR.
