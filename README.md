# Qore MacPorts Ports Collection

MacPorts overlay for **Qore 3.0** (with ONNX Runtime support in `ml` and bundled `tokenizer`), `onnxruntime`, and Qore modules.

## Setup

Clone this repository locally and index it (note: `/opt/local/var/macports/sources` is root-owned):

```sh
sudo mkdir -p /opt/local/var/macports/sources/qoretechnologies
sudo git clone https://github.com/qoretechnologies/macports-qore.git /opt/local/var/macports/sources/qoretechnologies/macports-qore
cd /opt/local/var/macports/sources/qoretechnologies/macports-qore
sudo portindex
```

Add the following line to `/opt/local/etc/macports/sources.conf` **above** the `[default]` entry:

```text
file:///opt/local/var/macports/sources/qoretechnologies/macports-qore
```

Then install Qore 3.0 (which automatically installs `onnxruntime` and all dependencies):

```sh
sudo port install qore
```

## Updating

To pull new port updates and upgrade installed packages:

```sh
cd /opt/local/var/macports/sources/qoretechnologies/macports-qore
sudo git pull
sudo portindex
sudo port selfupdate
sudo port upgrade outdated
```

## Verification

Verify ONNX Runtime (`ml`) and `tokenizer` support:

```sh
qore -n -l ml -l tokenizer -e 'printf("providers=%y tokenizer=%y\n", ML::ml_get_capabilities().onnx_providers, get_module_hash().hasKey("tokenizer"));'
```
