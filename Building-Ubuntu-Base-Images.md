New Base Image

    debootstrap --variant="minbase" --include="systemd-sysv" trusty ${TMPDIR} ${UBUNTU_MIRROR}
    chroot ${TMPDIR} 
    dpkg-divert --local --rename --add /sbin/initctl
    ln -sf /bin/true /sbin/initctl
    dpkg-divert --local --rename /usr/bin/ischroot 
    ln -sf /bin/true /usr/bin/ischroot