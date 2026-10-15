# Spack Container Image

Optional. Use this only if you cannot run on an AlmaLinux 9 GPVM, for example on
an SL7 machine or a laptop with CVMFS. On a GPVM, follow
[Spack Developer Build](Spack-Developer-Build) directly.

The image is Fermilab's `fnal-dev-el9` with the `-devel` system packages that the
Spack release expects under `/usr`. The commands on
[Spack Developer Build](Spack-Developer-Build) run unchanged inside it.

## Definition file

Save as `emphatic-el9-spack.def`:

```
Bootstrap: docker
# Same digest as /cvmfs/singularity.opensciencegrid.org/fermilab/fnal-dev-el9:devel
# on 2026-10-07.
From: fermilab/fnal-dev-el9@sha256:f55dfcdd8682046fba84ba8cb830e716a013dd1f5e2265942e23eee692b5b361

%labels
    Description fnal-dev-el9 plus the -devel RPMs the EMPHATIC Spack v1.1.1 release expects at /usr

%post
    # Packages behind the /usr externals in the Spack release that fnal-dev-el9:devel
    # lacks. libXdmcp-devel, libXxf86vm-devel, xcb-util-keysyms-devel and
    # xcb-util-wm-devel are in CRB, which the base image does not enable.
    dnf install -y --enablerepo=crb \
        gettext-devel gtk2-devel krb5-devel libdb-devel libuuid-devel \
        libXdmcp-devel libXv-devel libXxf86vm-devel libxshmfence-devel \
        mesa-libGL-devel ncurses-devel perl-devel python3-devel readline-devel \
        xcb-util-image-devel xcb-util-keysyms-devel xcb-util-renderutil-devel \
        xcb-util-wm-devel groff sqlite-devel
    dnf clean all

%test
    for h in krb5.h uuid/uuid.h ncurses.h readline/readline.h sqlite3.h \
             gtk-2.0/gtk/gtk.h GL/gl.h db.h libintl.h; do
        test -e /usr/include/$h || { echo "missing /usr/include/$h"; exit 1; }
    done
    command -v groff >/dev/null
```

## Build it

The image is about 1.1 GB. Building needs `--fakeroot` (or root) and network
access:

```bash
apptainer build --fakeroot emphatic-el9-spack.sif emphatic-el9-spack.def
```

## Run it

CVMFS repositories are mounted on first access from the host, and an access from
inside the container does not mount them. Touch them on the host first. The ROOT
in the release has paths into `/cvmfs/larsoft.opensciencegrid.org` built in, so
that repository must be mounted too.

```bash
for r in emphatic larsoft fermilab nova; do ls /cvmfs/$r.opensciencegrid.org > /dev/null; done
apptainer shell -B /cvmfs emphatic-el9-spack.sif
```

Apptainer mounts your home directory by default. Add `-B <dir>` for any other
directory you use, for example `-B /exp/emph` on a Fermilab machine.
