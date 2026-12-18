# Run the samadam bootstrap as an OCI container

We can quite easily create and run an OCI runtime bundle from our `Samadam` root filesystem using the `runc` tool, which is the reference implementation of an OCI-compliant container runtime engine created by `Docker`, and it is the runtime engine that `Docker` itself uses under the hood.

Following the example from the project homepage, but substituting in our own root filesystem tarball:

```sh
mkdir ~/samadam &&
cd    ~/samadam &&
mkdir   rootfs  &&

tar xf $BUILDROOT/samadam-bootstrap.tar.xz -C rootfs &&

runc spec --rootless &&
runc run samadam
```

`runc spec --rootless` generates a default `config.json` file for an empty rootless container. This works, but isn't quite what we want. To get the environment and run command set up the way we want, exit the container, and then edit the generated `config.json` file:

```sh
cat > config.json << "EOF"
{
  "ociVersion": "1.0.2-dev",
  "process": {
    "terminal": true,
    "user": {
      "uid": 0,
      "gid": 0
    },
    "args": [
      "bash",
      "--login",
      "+h"
    ],
    "env": [
      "PATH=/usr/bin",
      "TERM=xterm-256color",
      "PS1=(samadam) \\u:\\w $ ",
      "MAKEFLAGS=\"-j64\""
    ],
    "cwd": "/",
    "capabilities": {
      "bounding": [
        "CAP_AUDIT_WRITE",
        "CAP_KILL",
        "CAP_NET_BIND_SERVICE"
      ],
      "effective": [
        "CAP_AUDIT_WRITE",
        "CAP_KILL",
        "CAP_NET_BIND_SERVICE"
      ],
      "inheritable": [
        "CAP_AUDIT_WRITE",
        "CAP_KILL",
        "CAP_NET_BIND_SERVICE"
      ],
      "permitted": [
        "CAP_AUDIT_WRITE",
        "CAP_KILL",
        "CAP_NET_BIND_SERVICE"
      ],
      "ambient": [
        "CAP_AUDIT_WRITE",
        "CAP_KILL",
        "CAP_NET_BIND_SERVICE"
      ]
    },
    "rlimits": [
      {
        "type": "RLIMIT_NOFILE",
        "hard": 1024,
        "soft": 1024
      }
    ],
    "noNewPrivileges": true
  },
  "root": {
    "path": "rootfs",
    "readonly": false
  },
  "hostname": "samadam",
  "mounts": [
    {
      "destination": "/proc",
      "type": "proc",
      "source": "proc"
    },
    {
      "destination": "/dev",
      "type": "tmpfs",
      "source": "tmpfs",
      "options": [
        "nosuid",
        "strictatime",
        "mode=755",
        "size=65536k"
      ]
    },
    {
      "destination": "/dev/pts",
      "type": "devpts",
      "source": "devpts",
      "options": [
        "nosuid",
        "noexec",
        "newinstance",
        "ptmxmode=0666",
        "mode=0620"
      ]
    },
    {
      "destination": "/dev/shm",
      "type": "tmpfs",
      "source": "shm",
      "options": [
        "nosuid",
        "noexec",
        "nodev",
        "mode=1777",
        "size=65536k"
      ]
    },
    {
      "destination": "/tmp",
      "type": "tmpfs",
      "source": "tmpfs",
      "options": [
        "nosuid",
        "noexec",
        "nodev",
        "mode=1777",
        "size=126g"
      ]
    },
    {
      "destination": "/dev/mqueue",
      "type": "mqueue",
      "source": "mqueue",
      "options": [
        "nosuid",
        "noexec",
        "nodev"
      ]
    },
    {
      "destination": "/sys",
      "type": "none",
      "source": "/sys",
      "options": [
        "rbind",
        "nosuid",
        "noexec",
        "nodev",
        "ro"
      ]
    },
    {
      "destination": "/sys/fs/cgroup",
      "type": "cgroup",
      "source": "cgroup",
      "options": [
        "nosuid",
        "noexec",
        "nodev",
        "relatime",
        "ro"
      ]
    }
  ],
  "linux": {
    "uidMappings": [
      {
        "containerID": 0,
        "hostID": 1000,
        "size": 1
      }
    ],
    "gidMappings": [
      {
        "containerID": 0,
        "hostID": 1000,
        "size": 1
      }
    ],
    "namespaces": [
      {
        "type": "pid"
      },
      {
        "type": "ipc"
      },
      {
        "type": "uts"
      },
      {
        "type": "mount"
      },
      {
        "type": "cgroup"
      },
      {
        "type": "user"
      }
    ],
    "maskedPaths": [
      "/proc/acpi",
      "/proc/asound",
      "/proc/kcore",
      "/proc/keys",
      "/proc/latency_stats",
      "/proc/timer_list",
      "/proc/timer_stats",
      "/proc/sched_debug",
      "/sys/firmware",
      "/proc/scsi"
    ],
    "readonlyPaths": [
      "/proc/bus",
      "/proc/fs",
      "/proc/irq",
      "/proc/sys",
      "/proc/sysrq-trigger"
    ]
  }
}
EOF
```

And then execute:

```sh
runc run samadam
```

This gives us a proper `/tmp` directory in memory, uses fully-featured `bash` as the shell, turns off hashing to pick up rebuilt executables immediately, sets the prompt, terminal, and `MAKEFLAGS` that we want, and allows us to write to the underlying root filesystem from inside the container. It provides access to all of the kernel virtual filesystems we need. All that is missing is network access.

What happens when you run a command such as `docker run [registry.]<repo>[:tag]` or `podman run [registry.]<repo>[:tag]` is the following: [^1]
- If `tag` is not provided, set to `latest`
- If `registry` is not provided, set to configured defaults
- Check cache for image manifest matching `repo:tag`
- If found in cache, return it
- If not found in cache:
  - Check configured registries for image manifest matching `repo:tag`
  - Return first match
- Assemble root fileystem, using configured overlay storage driver, from layers in manifest
- Create `config.json` file from default options, image config, and command-line parameters 
- Execute `runc` to create a container from the resulting bundle and manage its lifecycle

And, of course, `runc` is just using the same kernel APIs as `unshare` under the hood, taking care of setting up the environment, changing root to the correct root filesystem, setting up mounts, and executing the right command to start PID 1 in the new namespace.

You can see how root filesystem assembly was implemented as of `v1.0.1` of `libcontainer` in the file [rootfs_linux.go](https://github.com/opencontainers/runc/blob/v1.0.1/libcontainer/rootfs_linux.go), which illustrates the claim in the prior page of hoops needed to jump through to get device nodes, since you cannot actually run `mknod` in a user namespace. Effectively, you just need to bind-mount them to the rootfs before chrooting into the container and unsharing.

Hopefully, this de-mystifies containers a bit.

---

[^1]: `Docker` and `podman` do a bit more than this, also creating storage pools and networks to attach running containers to.
