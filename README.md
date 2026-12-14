# Collectord Helm Charts

This repository contains [Helm](https://helm.sh/) charts for Collectord (by [Outcold Solutions](https://www.outcoldsolutions.com)).

## Usage

- For Monitoring Kubernetes in Splunk Enterprise and Splunk Cloud  please use [collectord-splunk-kubernetes](./charts/collectord-splunk-kubernetes/)
- For Monitoring OpenShift in Splunk Enterprise and Splunk Cloud please use [collectord-splunk-openshift](./charts/collectord-splunk-openshift/)
- For Monitoring Kubernetes (and OpenShift) in Elasticsearch please use [collectord-elasticsearch](./charts/collectord-elasticsearch/)
- For Monitoring Kubernetes (and OpenShift) in OpenSearch please use [collectord-opensearch](./charts/collectord-opensearch/)
- For Monitoring Kubernetes (and OpenShift) with Syslog (QRadar) please use [collectord-syslog](./charts/collectord-syslog/)

## Verifying images and charts

Outcold Solutions signs the container images and charts each Collectord release publishes with one key. That covers each `<version>` and `<version>-fips` tag of `collectorforkubernetes`, `collectorforopenshift` and `collectorfordocker`, and the Red Hat certified image.

The key's public half is [`cosign.pub`](./cosign.pub) in this repository, and the same file is served at <https://packages.outcold.solutions/cosign.pub>. Compare the two once, or verify with the copy from this repository. Verify what you pulled with [cosign](https://github.com/sigstore/cosign) 3.1.6 or later:

```bash
cosign verify --key https://packages.outcold.solutions/cosign.pub \
  registry.outcold.solutions/outcoldsolutions/collectorforkubernetes:<version>
```

The command is the same for the other images and their `-fips` tags, by tag or by digest. It also works where you pull them from instead:

- `docker.io/outcoldsolutions/<image>`
- `ghcr.io/outcoldsolutions/<image>`
- a registry you mirror them to, when the mirror copies the `sha256-<digest>.sig` tags with the images

For the charts, at `registry.outcold.solutions/outcoldsolutions/charts/<chart>`, `docker.io/outcoldsolutions/<chart>` or `ghcr.io/outcoldsolutions/charts/<chart>`:

```bash
cosign verify --key https://packages.outcold.solutions/cosign.pub \
  registry.outcold.solutions/outcoldsolutions/charts/collectord-splunk-kubernetes:<chart version>
```

The Red Hat certified image comes from `registry.connect.redhat.com`, which serves no signatures of ours. Its signature is kept beside the other OpenShift images, so point cosign there:

```bash
COSIGN_REPOSITORY=registry.outcold.solutions/outcoldsolutions/collectorforopenshift \
  cosign verify --key https://packages.outcold.solutions/cosign.pub \
  registry.connect.redhat.com/outcoldsolutions/collectorforopenshift:<version>
```

Resolving a tag on `registry.connect.redhat.com` takes your Red Hat registry login. Give the digest your cluster runs instead, `registry.connect.redhat.com/outcoldsolutions/collectorforopenshift@sha256:<digest>`, and cosign needs no login.

What a successful check means:

- The image or chart is exactly what Outcold Solutions' release pipeline built and signed for that digest. A release rehearsal signs its copies too, so the release notes remain the record of which versions were released.
- The signature is recorded in the public [Rekor](https://docs.sigstore.dev/logging/overview/) transparency log, which `cosign verify` checks by default. The record names only the key, the signature and hashes.

The signatures are cosign's `sha256-<digest>.sig` form. Each image's index is signed, and so is every platform manifest it lists, so a node that pulls one platform finds a signature for it. Admission policies that check cosign signatures with a public key can use the same key: OpenShift's `ClusterImagePolicy`, Kyverno, and Sigstore's policy-controller. Each image is signed under the name of the registry that stores it. For an image pulled through `registry.outcold.solutions`, that name is `ghcr.io/outcoldsolutions/<image>`, which a policy that matches the signed name exactly has to allow for. For the Red Hat certified image, a policy has to read the signature from `ghcr.io/outcoldsolutions/collectorforopenshift`, because `registry.connect.redhat.com` serves none of ours. Kyverno and policy-controller can be pointed at another repository for signatures. OpenShift's `ClusterImagePolicy` cannot: it reads signatures only from the repository an image is pulled from.

In OpenShift's `ClusterImagePolicy`, put `cosign.pub`, base64-encoded, in `rootOfTrust.publicKey.keyData`, and choose `signedIdentity.matchPolicy` for where you pull from:

- From Docker Hub or GHCR: `MatchRepository`.
- Through `registry.outcold.solutions`: `ExactRepository`, with `exactRepository.repository` set to `ghcr.io/outcoldsolutions/<image>`.

A cosign signature names a repository with no tag or digest. The default, `MatchRepoDigestOrExact`, refuses such a signature, and so does `RemapIdentity`. Adding Rekor's public key as `rekorKeyData` makes the policy require the Rekor record too, which every signature has.

Signing began with 26.10.3. The images and charts of 26.10.2 were signed after their release, so they verify too. Earlier versions carry no signature, and `cosign verify` fails for them. Nothing published apart from a Collectord release, such as a chart-only version, carries one.

## License

[OUTCOLD SOLUTIONS SOFTWARE LICENSE AGREEMENT](https://www.outcoldsolutions.com/legal/license-agreement/)