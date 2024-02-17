# Installing fm-dx-webserver on Linux

This guide will walk you through the steps to install fm-dx-webserver on a Linux-based system.

## Prerequisites

- Git
- FFmpeg
- GCC
- libssl-dev
- Node.js via NVM

## Installation Steps

### 1. Install Git and FFmpeg

```bash
sudo apt update
sudo apt install git ffmpeg -y
```

### 2. Download xdrd via Git

```bash
git clone https://github.com/kkonradpl/xdrd.git
```

### 3. Install GCC and libssl-dev

```bash
sudo apt install gcc libssl-dev -y
```

### 4. Build and Install xdrd

```bash
cd xdrd
sudo make install
```

### 5. Add yourself to the dialout group (so you can access your TEF)
```bash
sudo usermod -a -G dialout $USER
```

### 6. Install Node.js via NVM

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```

Close and reopen your terminal, or run `source ~/.bashrc` to apply changes.

Then install Node.js:

```bash
nvm install node
```

### 7. Download fm-dx-webserver via Git

```bash
git clone https://github.com/noobishsvk/fm-dx-webserver.git
```

### 8. Install Dependencies

```bash
cd fm-dx-webserver
npm install
```
### 9. Run xdrd in the background (change password to the password you want to use)

```bash
xdrd -p password -b
```

### 10. Run fm-dx-webserver from the fm-dx-webserver folder:

```bash
node .
```

This will start fm-dx-webserver. You can now access it using your Linux machine IP and continue with the web-based configuration.
