# OpenSandbox chart source

These readable chart directories were extracted from packages generated with
`helm package` from upstream OpenSandbox
commit `8408f65fbee36f6ffc04f04569ecb8cb3164983f`, release 1.3.0.
Source: https://github.com/opensandbox-group/OpenSandbox/tree/8408f65fbee36f6ffc04f04569ecb8cb3164983f/manifests/charts

Upstream chart source carries Apache-2.0 notices. No chart templates were modified.
The installer supplies runtime overrides separately. `source-sha256.json` pins
every extracted chart file; tests reject changed, missing or extra source files.
The archive hashes below record the original packages, which are not required
at runtime. Keep the base, controller,
gateway and server versions aligned. Optional fast-sandbox components are disabled.

| Package | SHA-256 |
| --- | --- |
| base-1.3.0.tgz | 1639466eac57ad145877b92619484fc2f4c260ce3da529c454a720e20000245f |
| opensandbox-controller-1.3.0.tgz | ac0e84df8886c6df4d72d9b903e885e05eaf6e0bc9c8176b0e1db9522da1e915 |
| ingress-gateway-1.3.0.tgz | 97771d269fe810ed60056bb9ae2062f1173998d6e03d9c7469090f8280344b89 |
| opensandbox-server-1.3.0.tgz | aa3010d0cee49a46ff552e7a3c8539124737fb39b0c7d44c59344e8f61dcd776 |

Release status: integration is under development. Packaging and Terraform
validation do not establish customer readiness or Autopilot compatibility.
