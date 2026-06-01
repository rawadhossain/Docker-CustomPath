# Docker Desktop Installation Guide (Custom Path on Windows)

This guide installs Docker Desktop with:

- Docker application: `D:\Program Files\Docker`
- Docker WSL data: `D:\Docker\wsl`
- Windows containers data: `D:\Docker`

---

## Step 1: Download Docker Desktop

Download Docker Desktop (AMD64)from:

https://www.docker.com/products/docker-desktop/

Place the installer somewhere convenient, for example:

```text
D:\Users\rawad\Downloads\Docker Desktop Installer.exe
```

---

## Step 2: Create Required Directories

Open PowerShell as Administrator:

```powershell
mkdir D:\Docker -Force
mkdir D:\Docker\wsl -Force
mkdir "D:\Program Files\Docker" -Force
```

---

## Step 3: Navigate to Installer Directory

Example:

```powershell
cd D:\Users\rawad\Downloads
```

Verify installer exists:

```powershell
Get-Item ".\Docker Desktop Installer.exe"
```

---

## Step 4: Install Docker Desktop

Run PowerShell as Administrator and execute:

```powershell
Start-Process `
-FilePath ".\Docker Desktop Installer.exe" `
-ArgumentList 'install --accept-license --installation-dir="D:\Program Files\Docker" --wsl-default-data-root="D:\Docker\wsl" --windows-containers-default-data-root="D:\Docker"' `
-Wait `
-Verb RunAs
```

Wait for installation to complete.

---

## Step 5: Launch Docker Desktop

Start Docker Desktop from the Start Menu.

Wait until:

```text
Engine running
```

appears in the bottom-left corner.

---

## Step 6: Verify Installation

### Verify Docker CLI

```powershell
Get-Command docker
```

Expected source:

```text
D:\Program Files\Docker\...
```

---

### Verify WSL Integration

```powershell
wsl -l -v
```

Expected output includes:

```text
docker-desktop
```

---

### Verify Docker Engine

```powershell
docker run hello-world
```

Expected output:

```text
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

---

## Step 7: Verify Custom Storage Location

Check Docker installation directory:

```powershell
Get-ChildItem "D:\Program Files\Docker"
```

Check Docker data directory:

```powershell
Get-ChildItem D:\Docker
```

Expected structure:

```text
D:\
├── Docker
│   └── wsl
└── Program Files
    └── Docker
```

---

## Useful Commands

### Check Docker Version

```powershell
docker --version
```

### Check Docker Status

```powershell
docker info
```

### List Containers

```powershell
docker ps -a
```

### List Images

```powershell
docker images
```

### Update WSL

```powershell
wsl --update
```

### Check WSL Version

```powershell
wsl --version
```

---

## Cleanup (Fresh Docker State)

Stop Docker Desktop and run:

```powershell
docker system prune -a
```

Remove all stopped containers, unused images, and networks:

```powershell
docker system prune -a --volumes
```

---

## Notes

- System Architecture: x64 / AMD64
- Tested on Windows 11
- Docker binaries stored on D drive
- Docker WSL data stored on D drive
- Suitable for WSL-based development workflows
- Works well with Ubuntu WSL, Cursor IDE, Kubernetes, and open-source development
