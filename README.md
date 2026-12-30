# Qore MacPorts Ports Collection

MacPorts overlay for **Qore 3.0** (with ONNX Runtime support in `ml` and bundled `tokenizer`), `onnxruntime`, and Qore modules.

## Setup

Clone this repository locally and register it in `/opt/local/etc/macports/sources.conf` **above** the default `[default]` line:

```sh
git clone https://github.com/qoretechnologies/macports-qore.git /opt/local/var/macports/sources/qoretechnologies/macports-qore
cd /opt/local/var/macports/sources/qoretechnologies/macports-qore
portindex
```

Add the following line to `/opt/local/etc/macports/sources.conf` before the `[default]` entry:

```text
file:///opt/local/var/macports/sources/qoretechnologies/macports-qore
```

Then install Qore 3.0 (which automatically installs `onnxruntime` and all dependencies):

```sh
sudo port install qore
```

Verify ONNX Runtime and `tokenizer` support:

```sh
qore -ne '%requires ml
%requires tokenizer
printf("providers=%y tokenizer=%y\n", ML::ml_get_capabilities().onnx_providers, get_module_hash().hasKey("tokenizer"));'
```
