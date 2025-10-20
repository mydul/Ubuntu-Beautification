# 🦋 Ubuntu Beautification & Optimization Guide (2025)

Make your Ubuntu setup **beautiful, fast, and modern** — a complete post-install customization and optimization guide for 2025.  
Everything here is safe, stable, and works on Ubuntu 22.04–25.10.

---

## ⚙️ 1. Update & Upgrade Everything

Start fresh:

```bash
sudo apt update && sudo apt upgrade -y && sudo apt autoremove -y
```

Then reboot:

```bash
sudo reboot
```

---

## 🧠 2. Essential Tools for a Smooth System

Install common utilities and codecs:

```bash
sudo apt install gnome-tweaks gnome-shell-extensions gnome-software-plugin-flatpak ubuntu-restricted-extras curl git zsh neofetch stacer -y
```

**What they do:**
- 🧩 **GNOME Tweaks** → customize themes, fonts, icons, cursor  
- 🪄 **GNOME Extensions** → enhance desktop (top bar, dash, etc.)  
- 📦 **Flatpak** → install modern apps  
- ⚙️ **Stacer** → system cleaner & performance monitor  
- 💻 **Neofetch** → show cool system info in terminal  
- 🐚 **Zsh** → modern, customizable shell  

---

## 💻 3. Make Your Terminal Awesome

### Install Zsh & Powerlevel10k

```bash
sudo apt install zsh git curl -y
chsh -s $(which zsh)
```

Restart your terminal or reboot.

---

### Install Oh My Zsh

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

This adds color, autocomplete, and themes.

---

### Add Powerlevel10k Theme (for ❯ ~/Projects style)

```bash
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k
```

Set it as your theme:

```bash
nano ~/.zshrc
```

Find:
```
ZSH_THEME="robbyrussell"
```

Replace with:
```
ZSH_THEME="powerlevel10k/powerlevel10k"
```

Save and reload:
```bash
source ~/.zshrc
```

Follow the Powerlevel10k wizard:
- Prompt shape: **❯**
- Style: **Lean** or **Rainbow**
- Save config to `.p10k.zsh`

---

### Install Fonts for Symbols

```bash
sudo apt install powerline fonts-powerline -y
```

If symbols look weird:
```bash
p10k configure
```

✅ Now your terminal should show:
```
❯ ~/Projects
```

---

## 🌈 4. Customize Desktop Appearance

Launch Tweaks:
```bash
gnome-tweaks
```

**Change:**
- Theme → `Yaru-dark`, `Adwaita-dark`, or **WhiteSur**
- Icons → **Papirus**, **Colloid**, or **Tela**
- Cursor → **Bibata (Modern Ice)**

Install icons:
```bash
sudo apt install papirus-icon-theme -y
```

Install Bibata cursor:
```bash
sudo add-apt-repository ppa:ubuntuhandbook1/bibata-cursor-theme -y
sudo apt update
sudo apt install bibata-cursor-theme -y
```

Then go to **Tweaks → Appearance → Cursor** → choose **Bibata Modern Ice**.

---

## 🖥️ 5. Add GNOME Extensions (Optional but Nice)

Install the Extension Manager:

```bash
sudo apt install gnome-shell-extension-manager -y
```

Open **Extension Manager → Browse** and install:
- **Dash to Dock** – dock at the bottom
- **User Themes** – change GNOME Shell theme
- **Vitals** – monitor CPU/RAM/temp
- **Blur My Shell** – adds transparency

---

## 🎨 6. Terminal Colors & Info

Make commands colorful:

```bash
echo "alias ls='ls --color=auto'" >> ~/.bashrc
echo "alias grep='grep --color=auto'" >> ~/.bashrc
source ~/.bashrc
```

Show system info each time you open terminal:
```bash
echo "neofetch" >> ~/.zshrc
```

---

## 🔒 7. Lock Screen & Login Beauty

Install tools:
```bash
sudo apt install gdm-tools -y
```

Change:
- Background image  
- Logo / user avatar  
- Cursor theme  

Extra extensions:
```bash
sudo apt install gnome-shell-extension-lockkeys gnome-shell-extension-dash-to-panel -y
```

---

## 🧹 8. System Cleanup

Free up space:
```bash
sudo apt autoremove -y && sudo apt autoclean -y
```

---

## 🧲 9. Bonus — Optional Eye Candy

Install modern customization tools:

```bash
flatpak install flathub com.github.GradienceTeam.Gradience
flatpak install flathub com.github.tchx84.Flatseal
```

- 🎨 **Gradience** – recolor GNOME themes  
- 🧩 **Flatseal** – manage Flatpak permissions  

---

## 💫 10. Restart & Enjoy

```bash
sudo reboot
```

✨ After reboot, you’ll have:
- A **modern, dark Ubuntu UI**
- A **stylish ❯ terminal prompt**
- A **smooth Bibata cursor**
- And **beautiful animations**

---

### 🧡 Made with love for the Ubuntu community.  
Feel free to fork, star ⭐, or share your own tweaks!
