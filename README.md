# Colab Desktop Stay-Alive (11 Hours)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hjklop464/iop8/blob/main/desktop.ipynb)

A high-performance Google Colab environment featuring **XFCE4 Desktop**, **Tailscale**, and **Chrome Remote Desktop (CRD)**.

## 🚀 Deployment Instructions

1. **Get your keys:**
   * **Tailscale:** [Admin Console](https://login.tailscale.com/admin/settings/keys) (Use an Ephemeral key).
   * **CRD:** [Headless Setup](https://remotedesktop.google.com/headless) (Copy the Debian Linux command).
2. **Launch:** Click the **Open In Colab** badge above.
3. **Configure:** Paste your keys into the form fields in the notebook.
4. **Keep Alive:** The notebook will generate and play `silence.m4a` to prevent the browser tab from sleeping.

---

## 🛠️ Notebook Source (`desktop.ipynb`)

*If you haven't created the file yet, create a file named `desktop.ipynb` in your **iop8** repo and paste the following JSON:*

```json
{
  "cells": [
    {
      "cell_type": "markdown",
      "source": [
        "# 🖥️ hjklop464 / iop8 - Desktop Session\n",
        "This session is configured for 11 hours of uptime."
      ]
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {},
      "outputs": [],
      "source": [
        "# @title 1. Install & Prepare Silence.m4a { display-mode: \"form\" }\n",
        "import os\n",
        "print(\"Installing Desktop Environment and Remote Tools...\")\n",
        "!wget [https://dl.google.com/linux/direct/chrome-remote-desktop_current_amd64.deb](https://dl.google.com/linux/direct/chrome-remote-desktop_current_amd64.deb)\n",
        "!dpkg --install chrome-remote-desktop_current_amd64.deb || apt-get install -f -y\n",
        "!curl -fsSL [https://tailscale.com/install.sh](https://tailscale.com/install.sh) | sh\n",
        "!DEBIAN_FRONTEND=noninteractive apt-get install -y xfce4 xfce4-goodies tightvncserver\n",
        "\n",
        "print(\"Generating silent audio keep-alive...\")\n",
        "!ffmpeg -f lavfi -i \"anullsrc=r=44100:cl=mono\" -t 10 -q:a 9 -acodec libmp3lame silence.m4a -y\n",
        "print(\"Ready.\")"
      ]
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "metadata": {},
      "outputs": [],
      "source": [
        "# @title 2. Start Services & 11-Hour Loop { display-mode: \"form\" }\n",
        "TAILSCALE_KEY = \"\" # @param {type:\"string\"}\n",
        "CRD_COMMAND = \"\" # @param {type:\"string\"}\n",
        "PIN = \"123456\" # @param {type:\"string\"}\n",
        "\n",
        "import os, time\n",
        "from IPython.display import Audio, display\n",
        "\n",
        "# 1. Start Tailscale\n",
        "os.system(\"tailscaled --tun=userspace-networking --socks5-server=localhost:1055 &\")\n",
        "os.system(f\"tailscale up --authkey={TAILSCALE_KEY} --hostname=colab-iop8 --accept-dns=false\")\n",
        "\n",
        "# 2. Start CRD\n",
        "os.system(f\"{CRD_COMMAND} --pin={PIN}\")\n",
        "os.system(\"echo 'exec startxfce4' > ~/.chrome-remote-desktop-session\")\n",
        "\n",
        "print(\"--- SYSTEM ONLINE ---\")\n",
        "print(\"Web Access: [https://remotedesktop.google.com/access](https://remotedesktop.google.com/access)\")\n",
        "\n",
        "# 3. Play Silence Loop\n",
        "display(Audio(\"silence.m4a\", autoplay=True))\n",
        "\n",
        "# 4. 11-Hour Keep-Alive\n",
        "for i in range(1, 12):\n",
        "    time.sleep(3600)\n",
        "    print(f\"Keep-alive: Hour {i} of 11.\")"
      ]
    }
  ],\n",
  "metadata": {\n",
    "kernelspec": {\n",
      "display_name": "Python 3",\n",
      "name": "python3"\n",
    }\n",
  },\n",
  "nbformat": 4,\n",
  "nbformat_minor": 0\n",
}
