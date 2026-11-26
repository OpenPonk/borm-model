# OpenPonk: BORM Model

[![Nightly](https://github.com/OpenPonk/borm-model/actions/workflows/nightly.yml/badge.svg)](https://github.com/OpenPonk/borm-model/actions/workflows/nightly.yml) [![Coverage Status](https://coveralls.io/repos/github/OpenPonk/borm-model/badge.svg?branch=master)](https://coveralls.io/github/OpenPonk/borm-model?branch=master)

Domain metamodel for [BORM](https://ccmi.fit.cvut.cz/methodologies/borm/) (Business Object Relation Modeling) in Pharo. For the diagram editor and simulator, see [`borm-editor`](https://github.com/OpenPonk/borm-editor).

![BORM meta-model](docs/borm-meta-model.png)

## Installation

See [openponk.org/#direct-installation](https://openponk.org/#direct-installation) for the supported Pharo version.

```smalltalk
Metacello new
	baseline: 'OpenPonkBormModel';
	repository: 'github://OpenPonk/borm-model';
	load.
```

## Documentation

Part of the [OpenPonk](https://openponk.org) platform. For architecture, the repository catalog, and contributing guidelines, see [`OpenPonk/.github`](https://github.com/OpenPonk/.github/blob/main/profile/README.md).
