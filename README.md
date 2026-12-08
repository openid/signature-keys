# OpenID Signature Keys 1.0

This repository contains the OpenID Signature Keys 1.0 draft specification.

## Overview

This specification defines HTTP header fields for use with HTTP Message Signatures (RFC 9421). The Signature-Key request header distributes the public keys used to verify signatures, with several key distribution schemes. The Accept-Signature-Scheme and Accept-Signature-Alg response headers state what a server accepts, the Signature-Error response header reports verification failures, and the Signature-Key-Cache response header lets a caller reference a previously presented assertion.

## Status

This document is being worked on by the OpenID Foundation AAuth Working Group. It was contributed as [draft-hardt-httpbis-signature-key-09](https://datatracker.ietf.org/doc/draft-hardt-httpbis-signature-key/09/).

The latest published draft is at [https://openid.net/specs/openid-signature-keys-1_0.html](https://openid.net/specs/openid-signature-keys-1_0.html).

## Additional Resources

- [Explainer](explainer.md): use cases and examples

## Builds

You can view the latest editors' draft at [https://openid.github.io/signature-keys/main.html](https://openid.github.io/signature-keys/main.html).

Previews for each branch of this project are automatically built and published at the URL https://openid.github.io/signature-keys/$branchname.html.
Previews for branches associated with pending Pull Requests are accessible using this pattern.

To build locally, install [mmark](https://github.com/mmarkdown/mmark) and [xml2rfc](https://pypi.org/project/xml2rfc/), then run `make`.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) to learn how to contribute to this project.

The working group is agent native. See [AI Assistance](CONTRIBUTING.md#ai-assistance) for how AI tools and agents may be used in meetings, on the mailing list, and on GitHub.

## Contact

For further information and to get involved, please visit the [OpenID Foundation AAuth Working Group website](https://openid.net/wg/aauth/) and the [working group repository](https://github.com/openid/aauth).
