# The Open Container Initiative

The Open Container Initiative was founded in 2015 by Docker and industry partners to create common standards for Linux container images. Specifically, the OCI publishes an image spec, which standardizes the on-disk format for storing a container image, and a runtime spec, which standardizes how to turn a container image into a runtime bundle and run it.

## Image spec

[OCI v1.0.1 Image specification](https://github.com/opencontainers/image-spec/releases/tag/v1.0.1)[^1]

The OCI image spec defines nine new MIME types, the most important of which are:
- `application/vnd.oci.descriptor.v1+json`: Content Descriptor
- `application/vnd.oci.layout.header.v1+json`: OCI Layout
- `application/vnd.oci.image.index.v1+json`: Image Index
- `application/vnd.oci.image.manifest.v1+json`: Image manifest
- `application/vnd.oci.image.config.v1+json`: Image config
- `application/vnd.oci.image.layer.v1.tar`: "Layer", as a tar archive

You can read the specification to get the details of how these file types work, but the simplest way to understand them quickly is to see an example. The `skopeo` tool for interacting with container registries can be used to save off an image in an OCI-compliant format:

```sh
skopeo copy docker://busybox oci:busybox
```

This will create a directory `busybox` in the directory you run `skopeo` from, which can be inspected:

```sh
tree busybox
```

```
busybox
├── blobs
│   └── sha256
│        ├── 37c1493cd5ea164a5fc4ea85b649851682ca5a954f3d301530042af65290a5c7
│        ├── b71f96345d44b237decc0c2d6c2f9ad0d17fde83dad7579608f1f0764d9686f2
│        └── e859dd626506a0ed3db022a4a3386f37fdf2a698eab9ef54c8826f48c72fffda
├── index.json
└── oci-layout
```

As you might guess, `index.json` is the image index, and `oci-layout` is the OCI layout, which is also in json format in spite of not having that as an extension. What are the blobs?

Let's read the metadata files to find out. `oci-layout` only contains the version. `index.json` tells us where to find the image manifest. A handy tool for reading json files is `jq` [^2]:

```sh
jq '.' busybox/index.json
```

```json
{
  "schemaVersion": 2,
  "manifests": [
    {
      "mediaType": "application/vnd.oci.image.manifest.v1+json",
      "digest": "sha256:e859dd626506a0ed3db022a4a3386f37fdf2a698eab9ef54c8826f48c72fffda",
      "size": 347
    }
  ]
}
```

This tells us that the blob `e859dd626506a0ed3db022a4a3386f37fdf2a698eab9ef54c8826f48c72fffda` is the manifest. Knowing this is also a plain-text json file, let us read it:

```sh
jq '.' busybox/blobs/sha256/e859dd626506a0ed3db022a4a3386f37fdf2a698eab9ef54c8826f48c72fffda
```

```json
{
  "schemaVersion": 2,
  "config": {
    "mediaType": "application/vnd.oci.image.config.v1+json",
    "digest": "sha256:37c1493cd5ea164a5fc4ea85b649851682ca5a954f3d301530042af65290a5c7",
    "size": 575
  },
  "layers": [
    {
      "mediaType": "application/vnd.oci.image.layer.v1.tar+gzip",
      "digest": "sha256:b71f96345d44b237decc0c2d6c2f9ad0d17fde83dad7579608f1f0764d9686f2",
      "size": 766607
    }
  ]
}
```

This tells us that the blob `37c1493cd5ea164a5fc4ea85b649851682ca5a954f3d301530042af65290a5c7` is the image config, which is also a json file, and `b71f96345d44b237decc0c2d6c2f9ad0d17fde83dad7579608f1f0764d9686f2` is the only image layer, and it is a gzip'd tar archive.

Layers in the "layers" array are always listed in order, so that you would create the root filesystem by first untarring the initial layer, then overlaying the subsequent layers on top of it, in order.

Armed with this knowledge, let's see what the image config json looks like:

```sh
jq '.' busybox/blobs/sha256/37c1493cd5ea164a5fc4ea85b649851682ca5a954f3d301530042af65290a5c7
```

```json
{
  "created": "2021-06-07T20:20:29.305375985Z",
  "architecture": "amd64",
  "os": "linux",
  "config": {
    "Env": [
      "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
    ],
    "Cmd": [
      "sh"
    ]
  },
  "rootfs": {
    "type": "layers",
    "diff_ids": [
      "sha256:5b8c72934dfc08c7d2bd707e93197550f06c0751023dabb3a045b723c5e7b373"
    ]
  },
  "history": [
    {
      "created": "2021-06-07T20:20:29.115815185Z",
      "created_by": "/bin/sh -c #(nop) ADD file:ab1db978794665f043ca88deb54915fffcc85a30b87600f6a59abaac27055ef8 in / "
    },
    {
      "created": "2021-06-07T20:20:29.305375985Z",
      "created_by": "/bin/sh -c #(nop)  CMD [\"sh\"]",
      "empty_layer": true
    }
  ]
}
```

We can see this provides metadata related to how the image was created, but also gives information about the root filesystem, what environment variables should be set in the container, and what command to run to start the container. [^3]

### Running a container without a container engine

The runtime spec provides a specification of how to turn the OCI files into a runtime bundle, a simpler format optimized for directly running the container. You may have noticed, however, that the OCI format on its own gives us all the information we need to run the container. So let's try that.

We know the root filesystem is a gzip'd tar archive, so let's unpack it into a new root we can directly execute the entrypoint in:

```sh
mkdir -pv bbrootfs &&
tar xf busybox/blobs/sha256/b71f96345d44b237decc0c2d6c2f9ad0d17fde83dad7579608f1f0764d9686f2 \
   -C  bbrootfs
```

To be able to execute the container without becoming root, since this container itself only has a root user in it, we need to utilize subuid and subgid mapping, which has to be done from the host system as root.

Assuming you don't already have these files (and you are user 1000 on your system):

```sh
sudo su -
```

```sh
echo "1000:100000:65536" > /etc/subuid &&
echo "1000:100000:65536" > /etc/subgid
```

You can now execute the specified command with the specified environment to run the container:

```sh
env -i PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin \
    unshare -rR bbrootfs sh
```

The `-r` flag to `unshare` tells Linux to map the user id of the caller to uid 0 in the new namespace, and the `-R` parameter plus `bbrootfs` argument tells it to execute the provided command with the directory `bbrootfs` as the root of the filesystem hierarchy in the new namespace.

We can now see that, from the perspective of the new namespace, we are root inside of it:

```
/ # id
uid=0(root) gid=0(root) groups=65534(nobody),65534(nobody),65534(nobody),0(root)
/ # whoami
root
```

This does not, however, actually elevate you to root in the parent namespace.

This demonstrates an alternative way to set up a container to using `bubblewrap`. The `unshare` command for creating a new namespace comes with the `util-linux` package, which any Linux system will already have, and uid/gid mapping is handled automatically rather than requiring running `newuidmap` and `newgidmap` in a separate terminal.

## Runtime spec

[OCI v1.0.2 Runtime specification](https://github.com/opencontainers/runtime-spec/releases/tag/v1.0.2)

I will not go into the details here, but the runtime specification expands quite a bit on exactly how to create a container from configuration files and image layers, as well as how to manage the lifecycle of a container, introducing standardized operations along with pre and post hooks for each that compliant runtime engines are expected to implement.

---

[^1]: The OCI releases specifications as GitHub releases, so the links are to the release pages, which in turn contain further links, including an html version of the specification, but you would have to download it to read it as GitHub does not host html files in releases directly on its own servers.

[^2]: `jq` queries the contents of a json-formatted stream, which will be read from a file if one is provided. The `'.'` query is the root element, so all we are getting here in using `jq` is formatting and syntax highlighting, but that can still make the output quite a bit more readable than raw text.

[^3]: Beware of the fact that commands used to build image layers are recorded in the image config. This is a common way that inexperienced developers leak credentials and other secrets.
