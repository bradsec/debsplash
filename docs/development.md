## Project Structure

```
debsplash/
├── main.go                      # Entry point
├── cmd/                         # CLI command routing
├── internal/
│   ├── backup/                  # Backup and restore logic
│   ├── config/                  # Paths and runtime config
│   ├── deps/                    # Auto-install missing system packages
│   ├── detect/                  # DE and login manager detection
│   ├── fileutil/                # Atomic file operations
│   ├── grub/                    # GRUB background handler
│   ├── imgutil/                 # Image resize/crop/validate
│   ├── lockfile/                # Concurrency lock for system-wide operations
│   ├── loginmgr/                # Login manager handler (GDM/LightDM/SDDM/SLiM)
│   ├── plymouth/                # Plymouth theme handler
│   └── safepath/                # Path validation and sanitization
├── Makefile
├── CHANGELOG.md
└── README.md
```
